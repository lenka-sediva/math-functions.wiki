# FAQ and Troubleshooting

### Windows says "Windows protected your PC" / "Unknown publisher"
The app is not code-signed. Click **More info → Run anyway**. If you want to be sure, [verify the download](Installation#verify-the-download).

### Does it work on macOS or Linux?
Not officially. The app overlays a GLFW window on a Swing window, which is not supported on macOS or Wayland. The JAR contains Linux and macOS libraries, but only Windows 10/11 is tested.

### Do I need Java?
Not for the Windows app (`MathFunctions3D-windows.zip`); Java is bundled. For `math-functions-all.jar` you need Java 21 or newer.

### The keys don't work
Click into the 3D view first, so it has the keyboard focus.

### "Error: the expression does not contain 't'"
The animation needs a formula with the time variable `t`, e.g. `sin(x+t)*cos(y+t)`.

### "Unknown function: '…'"
Check the spelling; see the list in [[Formula Syntax]]. Remember to write multiplication: `2*x`, not `2x`.

### Part of the surface is missing or flat
The function is not defined there (e.g. `sqrt` of a negative number, `log` of zero or a negative number, division by zero). Change the X/Y range or the formula.

### The surface looks jagged
Increase **Sampling (steps)** and click **Apply changes**.

### The animation is slow
Lower **Sampling (steps)**. During the animation the whole mesh is rebuilt every frame.

### I lost the surface and can't find it
Press **`R`** to reset the camera.
