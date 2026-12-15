# Building

## Requirements

- Qt 6.5 or newer (Widgets, Svg, Concurrent, Network)
- CMake 3.21+
- Ninja
- A C++17 compiler: MSVC or MinGW

## Build

```bash
cmake -S . -B build -G Ninja -DCMAKE_PREFIX_PATH=/path/to/Qt/6.x/<kit>
cmake --build build
```

Example Qt path: `C:/Qt/6.8.3/msvc2022_64`. With MinGW, put Qt's MinGW kit and the `bin` folder of the matching compiler on `PATH`.

## Deployment folder

Copy the Qt runtime DLLs next to the built `ParsOfisAraclari.exe` with `windeployqt`:

```bash
windeployqt --release "<deployment folder>\ParsOfisAraclari.exe"
```

## Setup package

[Inno Setup 6](https://jrsoftware.org/isinfo.php) must be installed.

```bash
iscc /DPayloadDir="<deployment folder>" /DOutputDir="<output folder>" packaging/installer.iss
```

The output is named `Pars-Ofis-Araclari-Setup-<version>.exe`.

## Portable package

Zip the whole deployment folder. Name it `Pars-Ofis-Araclari-Portable-<version>.zip`.

## Version number

The version lives in three places that must be updated together:

- `project(... VERSION ...)` in `CMakeLists.txt`
- `setApplicationVersion(...)` in `src/main.cpp`
- `AppVersion` in `packaging/installer.iss`

The exe's Windows version metadata (through `resources/app.rc.in`) comes from the CMake project version automatically; it needs no separate update. The package names in the README (`...-<version>.exe`) are updated by hand.
