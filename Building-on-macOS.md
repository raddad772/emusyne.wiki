# Building on macOS

These steps are for Apple Silicon Macs. They use [Homebrew](https://brew.sh) for every dependency.

## 1. Install the tools

Install the Xcode command-line tools (for git, the linker and the SDK), then the dependencies:

```bash
xcode-select --install
```

```bash
brew install llvm cmake ninja sdl3 vulkan-headers vulkan-loader molten-vk shaderc
```

`llvm` is Homebrew's upstream Clang (Xcode's clang is refused, see [Building](Building)). You don't need to put it on
your `PATH`: the build finds it in Homebrew's folder by itself.

## 2. Get the source

```bash
git clone --recursive https://github.com/raddad772/emusyne.git
```

```bash
cd emusyne
```

## Optional: exact Xbox blending

Homebrew's MoltenVK can't read a color attachment while drawing to it, so the Xbox renderer falls back to the
GPU's fixed blending, which some Xbox effects can't match exactly. A patched MoltenVK reads it through Metal's
framebuffer fetch instead. Building it needs the full Xcode app (from the App Store), not only the command-line
tools:

```bash
git clone -b framebuffer-fetch-local-read https://github.com/raddad772/MoltenVK.git ~/MoltenVK
```

```bash
cd ~/MoltenVK && export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer && ./fetchDependencies --macos && make macos
```

Then, in step 3, use `-DEMUSYNE_MOLTENVK_ICD="$HOME/MoltenVK/Package/Release/MoltenVK/dynamic/dylib/macOS/MoltenVK_icd.json"`
instead of the Homebrew one.

## 3. Configure and build

```bash
cmake --preset macos-release -DEMUSYNE_LOCAL_LIBS_DIR="$(brew --prefix)" -DEMUSYNE_MOLTENVK_ICD="$(brew --prefix)/etc/vulkan/icd.d/MoltenVK_icd.json" -DEMUSYNE_TEST_ENV=OFF
```

```bash
cmake --build cmake-build-macos-release --target emusyne-gui
```

The configure step should print `auto-selected Homebrew clang`. `EMUSYNE_LOCAL_LIBS_DIR` tells the build where
SDL3 lives, `EMUSYNE_MOLTENVK_ICD` names the MoltenVK to use (and to put in an app, below), and
`EMUSYNE_TEST_ENV=OFF` gives you a build like the released one.

For a debug build, use the `macos-debug` preset; it builds into `cmake-build-macos-debug`.

## 4. Run it

```bash
./cmake-build-macos-release/emusyne-gui/emusyne-gui
```

The build signs `emusyne-gui` with the hypervisor entitlement the PC and Xbox cores need. If you change the binary
afterwards (for example with `install_name_tool`), sign it again:

```bash
codesign --force --sign - --entitlements emusyne-host/hvf/el1.entitlements cmake-build-macos-release/emusyne-gui/emusyne-gui
```

## Make an app (optional)

To get `Emusyne.app` with its icon, carrying its own SDL3, Vulkan loader and MoltenVK so it also runs on Macs
without Homebrew:

```bash
tools/package-macos-app.zsh cmake-build-macos-release ~/Applications
```

This writes the app and a zip of it into `~/Applications`. The script refuses a build of a checkout with
uncommitted changes. Open the app from Finder, or with `open`. Xbox head tracking for spatial audio only works
in an app started that way.

## Updating

```bash
git pull
```

```bash
git submodule update --init --recursive
```

Then run the build command from step 3 again.
