# Architecture

## Overview

```
 ┌──────────────── Swing (EDT) ─────────────┐     ┌──────────── GL thread ─────────────┐
 │ App (JFrame)                             │     │ FunctionRenderer                   │
 │  ├─ placeholder panel  ◄── GLFW window ──┼─────┤  ├─ MathParser (compiled formula)  │
 │  └─ ControlPanel ── volatile fields ─────┼────►│  ├─ FunctionMesh (vertices, ...)   │
 └──────────────────────────────────────────┘     │  └─ GLCamera, lights, drawing      │
                                                  └────────────────────────────────────┘
```

## Packages

| Package / file | Purpose |
|----------------|---------|
| `lvl0fixpipeline.app.App` | Entry point; the Swing window, starting the GL thread, aligning the GLFW window |
| `lvl0fixpipeline.app.ControlPanel` | The right-hand control panel (Swing) |
| `lvl0fixpipeline.app.FunctionRenderer` | OpenGL rendering, input, camera, lights |
| `lvl0fixpipeline.app.FunctionMesh` | Sampling the function, normals, colors, triangles |
| `lvl0fixpipeline.app.ShuntingYard` | Infix → postfix conversion and postfix evaluation |
| `lvl0fixpipeline.app.parser.*` | `Tokenizer`, `Token`, `TokenType`, `MathParser`, `ParseException` |
| `lvl0fixpipeline.global` | Shared classes: `AbstractRenderer` (course code), `GLCamera`, `GluUtils` |
| `transforms`, `lwjglutils` | Course-provided libraries (git submodules) |

## 1. Parsing the formula

```
"sin(x) * 2"  →  Tokenizer  →  [sin, (, x, ), *, 2]  →  ShuntingYard  →  [x, sin, 2, *]  (RPN)
```

1. **Tokenizer** reads the string and creates tokens: numbers (including `1e-3`), variables `x y t`, constants `pi e` (replaced by numbers straight away), functions, operators, parentheses and commas.
   - **Unary minus**: a `-` at the start, after an operator or after `(` becomes the special operator `u-`.
   - `**` is turned into `^`.
2. **ShuntingYard.toPostfix()** converts the tokens to postfix notation (Reverse Polish Notation) using Dijkstra's Shunting-yard algorithm:
   - precedence: `^` (4) > `u-` (3) > `* / %` (2) > `+ -` (1)
   - `^` and `u-` are right-associative
   - the unary minus doesn't pop anything from the stack (so `2^-3` works)
   - a function name waits on the stack until its closing parenthesis
3. **ShuntingYard.evaluate()** evaluates the postfix list with a stack for given `x`, `y`, `t`.

**`MathParser`** compiles the formula only **once** (steps 1 and 2) and then just evaluates the postfix list for every grid point. `evaluateSafe()` returns `NaN` instead of throwing an exception, so math errors never crash the app.

## 2. Building the mesh (`FunctionMesh`)

1. **Sampling**: the function is evaluated on a regular grid of (steps+1) × (steps+1) points; the minimum and maximum of Z are found (ignoring `NaN`).
2. **Vertices and colors**: each point gets a position and a color from a gradient by its relative height: deep blue → cyan → green → yellow → orange → red.
3. **Normals** from partial derivatives using central differences:

   ∂z/∂x ≈ (z(x+Δ) − z(x−Δ)) / 2Δ, ∂z/∂y similarly, **N = normalize(−∂z/∂x, −∂z/∂y, 1)**

4. **Triangles**: each grid square is split into two triangles, so the mesh has steps² × 2 triangles.

## 3. Rendering (`FunctionRenderer`)

- OpenGL **fixed-function pipeline** (`GL_LIGHTING`, `glBegin/glEnd`)
- **Two directional lights**: a warm key light (top right) and a cool, weak fill light (from below)
- **Specular material** (shininess 40)
- **Orbit camera** (`GLCamera`) in spherical coordinates (azimuth, zenith, radius)
- **Projection**: perspective (`gluPerspective`) or orthographic
- The mesh is rebuilt only when needed: each frame during animation, otherwise only when the `meshDirty` flag is set (after *Apply changes*)

## 4. Two UI toolkits and threads

- The **Swing** window (control panel) runs on the Event Dispatch Thread.
- The **GLFW** window with OpenGL runs on its own thread, because the GLFW API is not thread-safe and must stay on one thread.
- The GLFW window has no decorations and is kept exactly over a placeholder Swing panel. When the Swing window is moved or resized, the GLFW window follows.
- On Windows, the GLFW window is "owned" by the Swing window (via its HWND), so it stays above it but not above other apps.
- Swing and the GL thread communicate through **`volatile` fields** (formula, range, steps, animation, flags). The GL thread reads them at the start of each frame.

## Tech stack

| Area | Technology |
|------|------------|
| Language | Java 21 |
| Graphics | OpenGL via LWJGL 3.4.1 (`lwjgl`, `lwjgl-glfw`, `lwjgl-opengl`, `lwjgl-stb`) |
| Windowing | GLFW + Java Swing |
| Build | Maven (compiler + shade plugin) |
| Distribution | `jpackage` (Windows app image with a bundled JRE) |
| CI/CD | GitHub Actions → GitHub Releases |
