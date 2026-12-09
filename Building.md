# Building Emusyne

Emusyne builds from source on macOS, Windows and Linux. Pick your platform:

- [Building on macOS](Building-on-macOS) (Apple Silicon)
- [Building on Windows](Building-on-Windows) (x64, with Docker or natively)
- [Building on Linux](Building-on-Linux) (x64, with Docker or natively)

## What every build needs

- **Upstream Clang 21 or newer.** Apple's Xcode clang, GCC and MSVC are refused at configure time: the SH-4
  interpreter's and the x86 recompiler's fast dispatch need `preserve_none`, which those compilers lack or break.
  Each platform page says where to get Clang. (`-DEMUSYNE_ALLOW_SLOW_COMPILER=ON` builds with another compiler
  anyway, but then the SH-4 interpreter runs about 4x slower and the x86 recompiler slower too.)
- **CMake 3.31 or newer** and **Ninja**. CMake 4.2 or newer is better: with it the build runs only as many of
  its largest compiles at once as your memory allows (about 3 GB each).
- **SDL3**, **Vulkan** (MoltenVK on macOS) and **glslc** (the shader compiler from shaderc or the Vulkan SDK).
- **The submodules.** Clone with `--recursive`, and after pulling run
  `git submodule update --init --recursive`.

## Hypervisor

The PC and Xbox cores run their guest CPU inside the host's hypervisor:

| Host | Needs |
|---|---|
| macOS | Hypervisor.framework. The build signs the program with the hypervisor entitlement for you. |
| Windows | The **Windows Hypervisor Platform** feature (Turn Windows features on or off), and virtualization (VT-x or AMD-V/SVM) enabled in the firmware. |
| Linux | KVM: virtualization enabled in the firmware, the `kvm_intel` or `kvm_amd` module loaded, read/write access to `/dev/kvm` (usually the `kvm` group), and Linux 5.9 or newer. |

The other cores need none of this.

## Build only what you run

Build the `emusyne-gui` target, as the platform pages do. Building everything (`ninja` alone, or `cmake --build`
without `--target`) also links about sixty test programs, which takes several gigabytes.
