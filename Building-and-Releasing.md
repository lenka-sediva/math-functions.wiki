# Building and Releasing

## Requirements

- **JDK 21** or newer
- **Maven 3**
- Git

## Clone

The `transforms` and `lwjglutils` packages are git submodules, so clone with `--recurse-submodules`:

```
git clone --recurse-submodules https://github.com/lenka-sediva/math-functions.git
cd math-functions
```

If you already cloned without it:

```
git submodule update --init
```

## Build and run

```
mvn package
java -jar target/math-functions-all.jar
```

`mvn package` creates a "fat" JAR, `target/math-functions-all.jar`, with all dependencies including the LWJGL native libraries (Windows, Linux, macOS). The main class is `lvl0fixpipeline.app.App`.

In an IDE (e.g. IntelliJ IDEA), open the project as a Maven project and run `lvl0fixpipeline.app.App`.

## Project layout

```
math-functions/
├─ .github/workflows/release.yml   CI/CD pipeline
├─ docs/images/                    images for the README
├─ src/
│  ├─ lvl0fixpipeline/app/         the application (my code)
│  │  └─ parser/                   formula tokenizer and parser
│  ├─ lvl0fixpipeline/global/      shared renderer, camera and GLU helpers
│  ├─ transforms/                  vectors and matrices (course code, submodule)
│  └─ lwjglutils/                  OpenGL helpers (course code, submodule)
├─ pom.xml
├─ LICENSE, NOTICE
└─ README.md
```

## CI/CD: GitHub Actions

The workflow `.github/workflows/release.yml` (**Build & Release**) runs on `windows-latest`:

- on every push to `master`, on pull requests and manually (`workflow_dispatch`) → it builds the app and stores the files as a workflow artifact
- on a pushed tag `v*` (e.g. `v1.2.0`) → it also publishes a **GitHub Release**

Steps:

1. Set up Temurin JDK 21 (with a Maven cache)
2. `mvn -B package` → the fat JAR
3. `jpackage --type app-image` → the `MathFunctions3D` app with a minimal bundled JRE (modules `java.desktop`, `jdk.unsupported`), zipped as `MathFunctions3D-windows.zip`
4. SHA-256 checksums → `SHA256SUMS.txt`
5. Upload the artifacts; for a tag, create the release with these three files

## How to publish a new version

```
git tag v1.1.0
git push origin v1.1.0
```

The version number in the app is taken from the tag (without the `v`).
