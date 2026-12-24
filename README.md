# DirectX 12 Clear Color (Static SDL3 + Clang/LLD)

Minimal DirectX 12 example (background color only) in C++20 using static **SDL3 3.4.22** (SDL3 callbacks and native Win32 `HWND` via `SDL_GetWindowProperties()`), double-buffered flip-model swap chain, and Clang/LLD (`clang-cl` / `lld-link`, MSVC, static `/MT` runtime with zero external DLL dependencies) in VSCodium (CMake Presets + Ninja + clangd + CodeLLDB) on Windows.

Step-by-step [Guide](https://ivan-enzhaev.github.io/tutorials/tools/clang/windows/dx12-clear-color-sdl3-static-clang-msvc-cpp-vscodium).

![Screenshot](screenshots/dx12-clear-color-sdl3-static-clang-msvc-cpp-vscodium.png)
