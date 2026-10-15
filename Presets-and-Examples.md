# Presets and Examples

## Built-in presets

| Preset | Formula | Animated |
|--------|---------|:--------:|
| Sinc | `sin(sqrt(x*x+y*y)) / (sqrt(x*x+y*y)+0.01)` | |
| Saddle | `x*x - y*y` | |
| sin·cos | `sin(x) * cos(y)` | |
| Cone | `sqrt(x*x+y*y)` | |
| Ripple | `sin(x*x+y*y)` | |
| Mexican hat | `(1-(x*x+y*y)/4)*exp(-(x*x+y*y)/4)` | |
| Wave+time | `sin(x+t)*cos(y+t)` | ✔ |
| Manta | `sin(x)+cos(y)+sin(x*y)` | |
| Spiral | `sin(atan2(y,x)*3+sqrt(x*x+y*y)-t*2)` | ✔ |
| Star | `sqrt(x*x+y*y)+3*cos(sqrt(x*x+y*y))-3.9` | |

The `+0.01` in *Sinc* prevents division by zero at the center.

## More formulas to try

| Description | Formula |
|-------------|---------|
| Gaussian bell | `exp(-(x*x+y*y)/4)` |
| Paraboloid | `(x*x + y*y) / 10` |
| Expanding circular wave | `sin(sqrt(x*x+y*y) - t*3)` |
| Breathing bell | `cos(t) * exp(-(x*x+y*y)/4)` |
| Egg crate | `sin(x) * sin(y)` |
| Pyramid | `-max(abs(x), abs(y))` |
| Steps | `floor(x) + floor(y)` |
| Monkey saddle | `(x^3 - 3*x*y^2) / 20` |

Formulas with `t` need the **Enable** checkbox in the *Animation* section.

## Tips

- The term `x*x+y*y` is the squared distance from the center; `sqrt(x*x+y*y)` is the distance itself. It is useful for anything round.
- If the surface is too tall or too flat, multiply or divide the formula, e.g. `(…) / 10`.
- For detailed functions (e.g. *Ripple* in a large range) increase **Sampling (steps)**.
