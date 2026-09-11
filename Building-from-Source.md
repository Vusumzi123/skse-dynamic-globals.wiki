# Building from Source

The plugin is cross-compiled from **Linux** (CachyOS) to a Windows `x64-windows-msvc`
target. A Windows host with Visual Studio would work too, but the documented path is the
Linux cross-compile.

## Prerequisites

- `clang-cl`, `lld-link`, `llvm-rc` (LLVM)
- `xwin` (Windows SDK + MSVC CRT sysroot)
- `vcpkg`
- `llvm-mingw` (only for the `directxtk` `fxc2` workaround)

## Build

```bash
export VCPKG_ROOT=$HOME/Projects/vcpkg
cmake --preset linux-clangcl
cmake --build --preset linux-clangcl
```

- Toolchain: `clang-cl` + `lld-link` + `llvm-rc`, Windows SDK/CRT via `xwin` sysroot.
- Dependencies: CommonLibSSE-NG **v7.5.1** (FetchContent), `nlohmann-json`, `tinyexpr`
  (vcpkg), `spdlog`/`fmt` (via CommonLibSSE).
- C++ standard: **C++23**.

## Output & verification

Output: `build/linux-clangcl/GlobalRules.dll` (PE32+ x86-64), exporting
`SKSEPlugin_Load/Query/Version`.

```bash
file build/linux-clangcl/GlobalRules.dll                 # PE32+ ... x86-64
llvm-readobj --coff-exports build/linux-clangcl/GlobalRules.dll   # SKSEPlugin_* exports
```

## Deploy

Copy `build/linux-clangcl/GlobalRules.dll` to
`…/Skyrim Special Edition/Data/SKSE/Plugins/`. See [[Installation]].

## Source tree

```
skse-globals/
  CMakeLists.txt            # FetchContent CommonLibSSE-NG v7.5.1 + add_commonlibsse_plugin
  CMakePresets.json         # linux-clangcl preset
  vcpkg.json                # nlohmann-json, tinyexpr
  cmake/toolchain-linux-clangcl.cmake
  custom-triplets/x64-windows-clangcl.cmake
  custom-ports/directxtk/   # Wine/fxc2 shader workaround
  PCH.h
  src/
    plugin.cpp              # entry point
    Rules.{h,cpp}           # rule model + JSON loader
    Config.{h,cpp}          # GlobalRules.json
    FormId.{h,cpp}          # identifier resolver
    Events.{h,cpp}          # event registry + context adapters
    Condition.{h,cpp}       # perk gate
    Expression.{h,cpp}      # tinyexpr wrapper
    Persistence.{h,cpp}     # co-save
    Engine.{h,cpp}          # match → gate → evaluate → write
```

The repository: https://github.com/Vusumzi123/skse-dynamic-globals
