# CUTE - Windows Overlay Demo

A standalone Win32 + DirectX 11 + Dear ImGui rendering demo for Windows x64.
It does not read another process, inspect game memory, or implement game-cheat functionality.

## GitHub Actions
Every push to main/master starts a Windows x64 build. You can also run it manually
from the repository Actions tab using **Build Windows x64**.

When the workflow succeeds, download the **CUTE-Windows-x64** artifact from the run summary.

## Local build
Requires Visual Studio 2022 C++ build tools, CMake 3.24+, and Git:

```powershell
cmake -S . -B build -A x64
cmake --build build --config Release
```

Dear ImGui is fetched from its upstream Git repository during CMake configure.
