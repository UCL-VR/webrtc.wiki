The expected development environment is Windows with Visual Studio, though the toolchain should support any common platform. The WebRtc project is part of Chromium, and built using the Chromium build tools.

The WebRtc library is meant to be used by browser _developers_ and the native API is not [standardised](https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API). Check the [discussion group](https://groups.google.com/g/discuss-webrtc) for breaking changes before working on the wrapper.

## Development Environment

The Chromium tools have three components:

* Utilities, such as fetch & gclient
* [GN](https://chromium.googlesource.com/chromium/src/tools/gn/+/48062805e19b4697c5fbd926dc649c78b6aaa138/README.md), the meta-build system for NinjaBuild
* [NinjaBuild](https://ninja-build.org/) itself, which actually builds the project

Additionally, the WebRtc fork uses dotnet to build both the managed and unmanaged components with an msbuild project (unity.msbuild).

Before beginning, ensure that you have all the [necessary Visual Studio components](https://chromium.googlesource.com/chromium/src/+/master/docs/windows_build_instructions.md) installed. These can be installed through the Visual Studio Installer.

* Desktop development with C++
* MFC/ATL support
* Windows 10 SDK version 10.0.19041 or higher
* SDK Debugging Tools (Debugging Tools for Windows)

### Getting depot-tools

1. Clone the Chromium Depot Tools into a directory

`git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git`

To avoid interfering with the system configuration, it is recommended to create a batch file to configure a terminal for Depot Tools.

2. Create a batch file with an adjusted PATH, and toolchain settings:

```
SET "PATH=D:\UCL\webrtc\webrtcbuild\depot_tools;%PATH%;"
SET DEPOT_TOOLS_WIN_TOOLCHAIN=0
SET GYP_MSVS_VERSION=2019
cmd /k
```

The `cmd /k` command at the end leaves the terminal open with the existing settings, so the environment is accessible by double clicking the batch file in explorer.

3. Run `gclient` without any arguments to ensure that all dependencies are downloaded.


### Getting the project

1. Fetch the webrtc part of Chromium into another directory (parallel to depot_tools). This creates the .gclient and src directory, under which the fork can be checked out.

```
mkdir webrtc_checkout
cd webrtc_checkout
fetch --nohooks --no-history webrtc
```

2. Perform GClient Sync. This will create the initial gclient files.

`gclient sync`

3. Fetch the fork over the existing checkout

```cd src
git remote add ucl git@github.com:UCL-VR/webrtc.git
git fetch ucl
git checkout ucl/ucl-main
```

4. Re-sync (with Delete, as there may be newer dependencies added since the last update to the fork). This can be done in `src`.

`gclient sync -D`

5. Generate the Visual Studio Solution. This will create the `sln` in `out/Default`, which can be used to attach the debugger to a running process.

`gn gen --ide=vs out\Default`

6. Add the webrtc managed `csproj` to the solution by using the `Add Existing Item` command. 

Once in Visual Studio, the project is more easily explored using the `Folder View` in `Solution Explorer`.

For further details see the Chromium Projects [Get the Code](https://www.chromium.org/developers/how-tos/get-the-code) page.

## NinjaBuild

The build is controlled by [NinjaBuild](https://chromium.googlesource.com/chromium/src/tools/gn/+/48062805e19b4697c5fbd926dc649c78b6aaa138/README.md). GN is driven through the `.gn` files throughout the project hierarchy. 

The `.gn` files define modules, that can be added as dependencies to higher modules, and the source files that make up those modules. If new source files should be added to the project, the `.gn` files for the module (or directory) must also be modified. As an example, see the initial [commit that added the .NET bindings](https://github.com/pixiv/webrtc/commit/01c4ce0a73a747f0106a8d5d5eb45be3aab3365a#diff-4eaebbcd1dc0da11e3a3ce488290bfc6).
