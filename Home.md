# 3D Math Functions — Wiki

**3D Math Functions** is a desktop app that turns a math formula `f(x, y, t)` into an interactive 3D surface you can rotate, zoom and animate. It is written in Java 21 with OpenGL (LWJGL 3) and was made as a university project for computer graphics (PGRF, FIM UHK).

![Application window](https://raw.githubusercontent.com/lenka-sediva/math-functions/master/docs/images/app-window.png)

## Contents

| Page | What you'll find there |
|------|------------------------|
| [[Installation]] | Downloading, running, verifying the download, system requirements |
| [[User Guide]] | The control panel, mouse and keyboard controls, display modes |
| [[Formula Syntax]] | Operators, precedence, functions, constants, variables, error messages |
| [[Presets and Examples]] | The 10 built-in presets and more formulas to try |
| [[Architecture]] | How the app works inside: parser, mesh, renderer, threading |
| [[Building and Releasing]] | Building from source, project layout, the GitHub Actions release pipeline |
| [[FAQ and Troubleshooting]] | Common problems and their solutions |

## Quick start

1. Download `MathFunctions3D-windows.zip` from the [latest release](https://github.com/lenka-sediva/math-functions/releases/latest).
2. Unzip it and run `MathFunctions3D.exe`.
3. Type a formula such as `sin(x) * cos(y)` and click **Apply changes**.

## License

The original code is released under the [MIT License](https://github.com/lenka-sediva/math-functions/blob/master/LICENSE). The course-provided code (`transforms`, `lwjglutils` and `AbstractRenderer.java`) is not covered by this license, see [NOTICE](https://github.com/lenka-sediva/math-functions/blob/master/NOTICE).
