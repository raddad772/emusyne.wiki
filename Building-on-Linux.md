# Building on Linux

These steps are for x64 Linux. There are two ways:

- **Docker** (recommended): works on any distribution and installs nothing else. The program it builds needs glibc 2.39 or
  newer (Ubuntu 24.04 or later, or a distribution of similar age).
- **Native**: the steps below are for Ubuntu 24.04. Other distributions need the same pieces under their own
  package names.

To run the PC and Xbox cores, enable virtualization (VT-x or AMD-V/SVM) in your PC's firmware, and give your user
access to `/dev/kvm`. On most distributions that means joining the `kvm` group, then logging out and back in:

```bash
sudo usermod -aG kvm "$USER"
```

## With Docker

Install Docker (for example `sudo apt install docker.io` on Ubuntu, then add yourself to the `docker` group), then:

```bash
git clone --recursive https://github.com/raddad772/emusyne.git
```

```bash
cd emusyne && EMUSYNE_PRESETS=linux-x64-release EMUSYNE_CMAKE_ARGS=-DEMUSYNE_TEST_ENV=OFF tools/linux/x64/build-emusyne-gui.sh
```

The first run builds the Docker image, which takes a while. The script writes
`artifacts/emusyne-gui-linux-x64-release.tar.gz`, which holds `emusyne-gui` and the libraries it needs. Extract
it anywhere and run `./emusyne-gui` from that folder.

## Native (Ubuntu 24.04)

### 1. Install the packages

```bash
sudo apt install build-essential git curl wget gnupg lsb-release software-properties-common pkg-config python3-venv glslc libvulkan-dev libasound2-dev libpulse-dev libdbus-1-dev libibus-1.0-dev libudev-dev libegl1-mesa-dev libgl1-mesa-dev libwayland-dev wayland-protocols libx11-dev libxcursor-dev libxext-dev libxi-dev libxinerama-dev libxkbcommon-dev libxkbcommon-x11-dev libxrandr-dev libxrender-dev libxss-dev libxtst-dev
```

### 2. Install Clang 22 and libc++

Ubuntu's own Clang is too old. Install the upstream one from [apt.llvm.org](https://apt.llvm.org):

```bash
curl -fsSL https://apt.llvm.org/llvm.sh -o llvm.sh && sudo bash llvm.sh 22
```

```bash
sudo apt install libc++-22-dev libc++abi-22-dev
```

### 3. Install CMake and Ninja

Ubuntu's CMake is too old as well. Install a current one in its own folder:

```bash
python3 -m venv ~/.local/cmake && ~/.local/cmake/bin/pip install "cmake>=3.31" ninja
```

```bash
export PATH="$HOME/.local/cmake/bin:$PATH"
```

### 4. Build SDL3

Ubuntu 24.04 has no SDL3 package, so build it into `~/.local/sdl3`:

```bash
curl -LO https://github.com/libsdl-org/SDL/releases/download/release-3.4.4/SDL3-3.4.4.tar.gz && tar xzf SDL3-3.4.4.tar.gz
```

```bash
cmake -S SDL3-3.4.4 -B sdl3-build -GNinja -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX="$HOME/.local/sdl3" -DSDL_TEST_LIBRARY=OFF && cmake --build sdl3-build && cmake --install sdl3-build
```

### 5. Get newer Vulkan headers

Ubuntu 24.04's Vulkan headers are too old for the Xbox renderer. Put Khronos' headers in
`~/.local/vulkan-headers` (Ubuntu's Vulkan library stays):

```bash
curl -L https://github.com/KhronosGroup/Vulkan-Headers/archive/refs/tags/vulkan-sdk-1.3.290.0.tar.gz | tar xz && mkdir -p ~/.local/vulkan-headers && cp -r Vulkan-Headers-vulkan-sdk-1.3.290.0/include ~/.local/vulkan-headers/
```

### 6. Get the source and build

```bash
git clone --recursive https://github.com/raddad772/emusyne.git
```

```bash
cd emusyne && cmake --preset linux-x64-release -DEMUSYNE_LOCAL_LIBS_DIR="$HOME/.local/sdl3" -DVulkan_INCLUDE_DIR="$HOME/.local/vulkan-headers/include" -DEMUSYNE_TEST_ENV=OFF -DCMAKE_C_COMPILER=clang-22 -DCMAKE_CXX_COMPILER=clang++-22 -DCMAKE_CXX_FLAGS=-stdlib=libc++ "-DCMAKE_EXE_LINKER_FLAGS=-stdlib=libc++ -rdynamic"
```

```bash
cmake --build cmake-build-linux-x64-release --target emusyne-gui
```

### 7. Run it

The program looks for SDL3 next to itself, so copy it in once:

```bash
cp -L ~/.local/sdl3/lib/libSDL3.so.0 cmake-build-linux-x64-release/emusyne-gui/
```

```bash
./cmake-build-linux-x64-release/emusyne-gui/emusyne-gui
```
