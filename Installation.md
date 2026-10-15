# Installation

## Requirements

- **Windows 10 or 11**
- A graphics card with OpenGL support (any common GPU or integrated graphics)

> The app places a borderless GLFW (OpenGL) window over a Swing window. This technique is not supported on **macOS** or **Wayland**, so only Windows is supported.

## Option 1: Windows app (recommended)

No installation and no Java needed. Java is bundled in the app.

1. Open the [latest release](https://github.com/lenka-sediva/math-functions/releases/latest).
2. Download **`MathFunctions3D-windows.zip`**.
3. Unzip it anywhere (e.g. to the Desktop).
4. Double-click **`MathFunctions3D.exe`**.

### "Windows protected your PC"

Windows SmartScreen shows this warning (also "Unknown publisher") for every new app that is not code-signed. Code signing costs money, so this app isn't signed. The warning does not mean the app is harmful.

Click **More info → Run anyway**.

## Option 2: JAR file (if you have Java 21+)

Download `math-functions-all.jar` from the same release and run:

```
java -jar math-functions-all.jar
```

This way, there is no SmartScreen warning.

## Verify the download

Every release includes a `SHA256SUMS.txt` file. In the folder with the downloaded file, run:

```
certutil -hashfile MathFunctions3D-windows.zip SHA256
```

The result must match the line for that file in `SHA256SUMS.txt`. You can also scan the file on [VirusTotal](https://www.virustotal.com).

All release files are [built automatically by GitHub Actions](https://github.com/lenka-sediva/math-functions/actions) straight from the source code in the repository, see [[Building and Releasing]].

## Option 3: Build from source

See [[Building and Releasing]].
