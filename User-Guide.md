# User Guide

The window has two parts:

- **Left**: the 3D view of the surface (OpenGL)
- **Right**: the control panel

## Control panel

### Function f(x, y, t)
A text field for the formula. See [[Formula Syntax]] for what you can type.

### Presets
A drop-down list with 10 ready-made functions. Choosing one fills in the formula field. See [[Presets and Examples]].

### X / Y axis range
`X min`, `X max`, `Y min`, `Y max`: the area in which the function is drawn. The default is −6 to 6 on both axes. The minimum must be smaller than the maximum.

### Sampling (steps)
The number of grid divisions per axis, **10–300** (default 80, step 10). More steps give a smoother surface but need more computation: with 300 steps the function is evaluated about 90,000 times for each frame of an animation.

### Apply changes
Applies the formula, range and number of steps. The status line at the bottom shows `OK: <formula>` or an error message.

### Animation (variable t)
- **Enable**: starts the animation. The formula must contain the variable `t` (time), otherwise you get the error *"the expression does not contain 't'"*.
- **Speed**: a slider from 1 to 20.

Time `t` grows by about 0.016 × speed each frame (≈ 60 FPS).

### Bottom bar
- Color legend of the axes: **X = red**, **Y = green**, **Z = blue**
- The **About** button

## Mouse controls

| Input | Action |
|-------|--------|
| Left mouse drag | Rotate (orbit) the camera around the surface |
| Right mouse drag | Pan the camera |
| Mouse wheel | Zoom |

## Keyboard controls

Click into the 3D view first, so it receives the keys.

| Key | Action |
|-----|--------|
| `W` `A` `S` `D` | Move the camera |
| `Q` / `E` | Turn the camera left / right |
| `X` / `Y` / `Z` | View from the X / Y / Z axis |
| `P` | Toggle perspective / orthographic projection |
| `R` | Reset the camera |
| `M` | Toggle wireframe |
| `N` | Show surface normals |
| `O` | Toggle coordinate axes |
| `K` | Toggle ground grid |
| `Esc` | Quit |

## Display modes

- **Lit surface**: the default. The surface is colored by height (Z): deep blue → cyan → green → yellow → orange → red. It is lit by two lights: a warm key light from above and a cool fill light from below.
- **Wireframe** (`M`): only the edges of the triangles.
- **Normals** (`N`): short yellow lines that show the surface normal (drawn at every 5th vertex).
- **Axes** (`O`) and **grid** (`K`): help with orientation. The grid is drawn below the surface.

## Undefined values

Points where the function isn't defined (e.g. `sqrt` of a negative number, division by zero, `log(0)`) don't crash the app. Their value is replaced, so the surface may look flat or cut off in those areas.
