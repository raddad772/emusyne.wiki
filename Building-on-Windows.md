# Building on Windows

There are two ways to build the Windows version. Both use the same compiler (llvm-mingw: upstream Clang with
libc++) and produce the same `emusyne-gui.exe`.

- **Docker** (recommended): the least to install by hand. Docker supplies the whole toolchain.
- **Native**: for those who want it. You set up the toolchain on Windows yourself, which takes more steps;
  in return, rebuilds are faster and debugging is easier.

The PC and Xbox cores run on the Windows Hypervisor Platform (WHP). Both ways build it in: llvm-mingw comes with
its header and import library (`winhvplatform.h`, `libwinhvplatform.a`), so there is nothing extra to install.
The configure step prints `Windows Hypervisor Platform: ...` when it finds them, and a warning when it doesn't.

To run the PC and Xbox cores, turn on **Windows Hypervisor Platform** in Windows Features (Turn Windows features
on or off), make sure virtualization (VT-x or AMD-V/SVM) is enabled in your PC's firmware, and restart.

If emusyne says it was built without Windows Hypervisor Platform support, look for that configure line or warning
in the build's output: the warning names what was looked for and where.

## With Docker

### 1. Install WSL and Docker Desktop

In an administrator PowerShell, install WSL with Ubuntu, then restart Windows:

```powershell
wsl --install -d Ubuntu
```

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/). In its settings, under
Resources > WSL integration, turn on integration for Ubuntu.

### 2. Get the source (in the Ubuntu shell)

Open Ubuntu from the Start menu. Keep the source in Ubuntu's own home folder, not under `/mnt/c`, since builds
on the Windows drive are much slower.

```bash
sudo apt update && sudo apt install -y git
```

```bash
git clone --recursive https://github.com/raddad772/emusyne.git ~/emusyne
```

### 3. Build

```bash
cd ~/emusyne && EMUSYNE_PRESETS=windows-clang-mingw-release EMUSYNE_CMAKE_ARGS=-DEMUSYNE_TEST_ENV=OFF tools/windows/clang-mingw/build-emusyne-gui.sh
```

The first run builds the Docker image, which takes a while. The script writes
`artifacts/emusyne-gui-windows-clang-mingw-release.zip`, which holds `emusyne-gui.exe` and the four DLLs it
needs (`SDL3.dll`, `libc++.dll`, `libunwind.dll`, `libwinpthread-1.dll`).

### 4. Run it

Open the artifacts folder in File Explorer:

```bash
explorer.exe artifacts
```

Copy the zip to a Windows folder, extract it, and run `emusyne-gui.exe`. Vulkan comes from your graphics driver.

The same script also runs on Linux or macOS with Docker installed.

## Native

### 1. Install the tools

The versions in brackets are the ones tested; newer ones should work.

- Git for Windows (2.37):

  ```powershell
  winget install -e --id Git.Git
  ```

- CMake 3.31 or newer, 4.x included (3.31.12 and 4.5.1). The build script uses `C:\cmake\bin` if it exists,
  otherwise the `cmake` on your `PATH`:

  ```powershell
  winget install -e --id Kitware.CMake
  ```

- The Vulkan SDK (1.4.350.0), for `glslc` and the Vulkan headers. It installs into `C:\VulkanSDK\<version>`,
  and the build script takes `glslc` from the newest one:

  ```powershell
  winget install -e --id KhronosGroup.VulkanSDK
  ```

- llvm-mingw, the UCRT x86_64 build (Clang 22.1.8): download `llvm-mingw-<date>-ucrt-x86_64.zip` from
  [llvm-mingw's releases](https://github.com/mstorsjo/llvm-mingw/releases) and extract it so that
  `C:\llvm-mingw\bin\clang.exe` exists. It includes the Windows Hypervisor Platform's header and import library.
- Ninja (1.13.2): put `ninja.exe` from `ninja-win.zip` ([Ninja's releases](https://github.com/ninja-build/ninja/releases))
  into `C:\llvm-mingw\bin`.
- SDL3 (3.4.12): download `SDL3-devel-3.4.x-mingw.zip` from [SDL's releases](https://github.com/libsdl-org/SDL/releases)
  and extract it into `C:\dev\deps`, so you have `C:\dev\deps\SDL3-3.4.x\x86_64-w64-mingw32`. The build script
  takes the newest `SDL3-<version>` folder there.

Your own toolchain works too if it is upstream Clang 21 or newer with libc++ and the `x86_64-w64-mingw32` target:
pass its folder with `-LlvmMingwRoot`. For the PC and Xbox it also needs `winhvplatform.h` and
`libwinhvplatform.a` (mingw-w64 has both); without them, install the Windows SDK, whose `WinHvPlatform.h` and
`WinHvPlatform.lib` the build uses instead (it takes the newest installed SDK that has them):

```powershell
winget install -e --id Microsoft.WindowsSDK.10.0.26100
```

The build refuses an older Clang, GCC and MSVC, because the SH-4 interpreter's and the x86 recompiler's fast
dispatch need upstream Clang. (Configuring with CMake yourself, `-DEMUSYNE_ALLOW_SLOW_COMPILER=ON` builds anyway,
with the SH-4 interpreter about 4x slower and the x86 recompiler slower too.)

### 2. Give llvm-mingw the Vulkan headers and import library

The mingw toolchain only looks inside its own folder. Copy the `vulkan` and `vk_video` folders from
`C:\VulkanSDK\<version>\Include` into `C:\llvm-mingw\x86_64-w64-mingw32\include`.

Then make the import library from the Vulkan loader your graphics driver installed. llvm-mingw has both tools;
run them in any folder:

```powershell
C:\llvm-mingw\bin\gendef.exe C:\Windows\System32\vulkan-1.dll
```

```powershell
C:\llvm-mingw\bin\llvm-dlltool.exe -m i386:x86-64 -D vulkan-1.dll -d vulkan-1.def -l C:\llvm-mingw\x86_64-w64-mingw32\lib\libvulkan-1.dll.a
```

You only link against this library; at run time the program uses the driver's `vulkan-1.dll`.

### 3. Get the source

```powershell
git clone --recursive https://github.com/raddad772/emusyne.git
```

### 4. Build

```powershell
cd emusyne; powershell -ExecutionPolicy Bypass -File tools\windows\clang-mingw\build-native-windows.ps1
```

The script checks every tool and folder above and names anything missing, the Windows Hypervisor Platform files
included (`-NoWhp` builds without them, and then the PC and Xbox will not run). It builds into
`cmake-build-windows-clang-mingw-release`, and copies `SDL3.dll`, `libc++.dll`, `libunwind.dll` and
`libwinpthread-1.dll` next to the programs. Run `cmake-build-windows-clang-mingw-release\emusyne-gui\emusyne-gui.exe`.

It runs up to 16 compiles at once. On a 4-core laptop, or if the build stops with out-of-resources errors, add
`-Jobs 4` (the build then takes about 11 minutes on a Ryzen 5 PRO 4650U).

For a debug build, add `-Presets windows-clang-mingw-debug`. If your tools are in other folders, pass
`-LlvmMingwRoot`, `-Sdl3Dir`, `-Glslc` or `-CMakeBin`.
