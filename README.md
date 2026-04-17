# Raylib with Zig Basic Setup
 This is just me creating and building the default raylib project.

## From Raylib Template
See [Raylib-zig GitHub](https://github.com/raylib-zig/raylib-zig)
- Basically I would download the repo as zip, then run:
```bash
project_setup.sh <project_name>
```
- After that you can move that folder anywhere

## Setup Raylib
```bash
zig fetch --save git+https://github.com/raylib-zig/raylib-zig#devel
```
- If you want to use the web then do this as well:
```bash
zig fetch --save=emsdk git+https://github.com/emscripten-core/emsdk#4.0.9
```

## Build
- To just build an exe for your current OS:
```bash
zig build
```
- To build a windows exe:
```bash
zig build -Dtarget=x86_64-windows
```
