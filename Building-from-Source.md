# Building from Source

JUCE 8.0.15 and Catch2 v3.16.0 are fetched by CMake on the first configure. You need a C++20 compiler, CMake 3.25 or
newer and Git.

```sh
git clone https://github.com/atze187/dubgedrifted.git
cd dubgedrifted
```

## Windows

Visual Studio with the "Desktop development with C++" workload.

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1 all
```

`build.ps1` also has `configure`, `build`, `test` and `validate`. `validate` runs the Steinberg VST3 validator and
pluginval at strictness level 5; pluginval has to be placed in `tools/bin/pluginval.exe`.

## macOS

Xcode command line tools, CMake and Ninja.

```sh
cmake --preset macos-universal
cmake --build --preset macos-release --parallel
ctest --preset macos-release
```

## Linux

```sh
sudo apt-get install -y ninja-build xvfb libasound2-dev libjack-jackd2-dev \
  libfreetype-dev libfontconfig1-dev libx11-dev libxcomposite-dev libxcursor-dev libxext-dev \
  libxinerama-dev libxrandr-dev libxrender-dev libcurl4-openssl-dev \
  mesa-common-dev libgl1-mesa-dev libgtk-3-dev libgtkmm-3.0-dev

cmake --preset linux-x64
cmake --build --preset linux-release --parallel
xvfb-run -a ctest --preset linux-release
```

## More

Artefact paths, the CPU budget test, UI snapshots, the factory bank generator and CI are described in
[docs/building.md](https://github.com/atze187/dubgedrifted/blob/main/docs/building.md).
