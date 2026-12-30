# TickCam 1.4.0 — Minecraft 1.21.11 (Fabric)

Client-side recording and in-game playback source project.

## GitHub Actions build (recommended)

1. Create a GitHub repository.
2. Extract this ZIP and upload the **contents** of the extracted folder to the repository root. The root must contain `build.gradle`, `gradle.properties`, `settings.gradle`, `src/`, and `.github/`.
3. Commit the upload. The **Build TickCam** workflow starts automatically. It can also be started from the repository's **Actions** tab with **Run workflow**.
4. Wait for the workflow to finish. Download `tickcam-1.4.0-minecraft-1.21.11` from the successful run's Artifacts section.
5. Extract that artifact ZIP and install `tickcam-1.4.0.jar` in the `mods` folder of a Minecraft **1.21.11 Fabric** profile.

The workflow installs Java 21 and Gradle 9.9.4, compiles the mod, checks the resulting JAR's metadata and required class files, and only then uploads the artifact. A successful green workflow run is the build verification; this source ZIP itself is not a precompiled JAR.

## Local build

Requirements: Java 21 and Gradle 9.9.4.

```bash
gradle --no-daemon clean build
```

The distributable (remapped) JAR is:

```text
build/libs/tickcam-1.4.0.jar
```

Do not install a `*-dev.jar` or `*-sources.jar` file if those are also present.

## Runtime requirement: FFmpeg

TickCam calls FFmpeg to encode video, decode recorded sounds, and play recordings. FFmpeg is **not included** in this repository. Install it separately and make sure `ffmpeg` is available on `PATH`, or place `ffmpeg.exe` in the game's `tickcam` folder on Windows.

## Target build versions

- Minecraft: `1.21.11`
- Java: `21`
- Fabric Loader dependency: `0.20.1`
- Yarn mappings: `1.21.11+build.4`
- Fabric API: `0.141.7+1.21.11`
- Fabric Loom: `1.20`
- Gradle: `9.9.4`

## Controls

- `F8`: open TickCam menu
- `F9`: start/stop recording

If GitHub Actions reports a failed build, open the failed run, expand the first red step, and share its full error log. Do not install an artifact unless the workflow completes successfully.
