# Introduction

This page describes how to configure a VM to build the WebRtc for Android and Linux. It is possible to cross-compile to Windows but that is not supported in this document. We recommend using a Windows VM for that.

These instructions are tested on a Windows 10 Hyper-V Ubuntu default image, though were differences to other images are known they are noted.

# Notes

* Docker is not supported because snapsd, which is a dependency of install-build-deps-android.sh, does not work in Docker.
* Hyper-V on Windows 10 Enhanced Session does not work. The easiest way to complete the instructions below is to `sudo apt install openssh-server` and use Putty to interact with the machine.
* Beware Hyper-V also puts the machine on an internal switch. Create a new virtual switch with mode set to external and set this as the VM's switch to connect to the internet.
* Yet more Hyper-V: the virtual hard disk size is initially limited to 12GB. Expand this using the Edit Disk... option under Actions (right hand pane) to 25 GB.

# Instructions

1. Install a copy of Ubuntu 20.04 (LTS) and configure it with default locale settings.

2. Create a user called `user`

3. Uninstall conflicting packages

* `openjdk-jre > 8`[1]

4. Run `sudo apt-get update`

5. Install necessary packages

* `sudo apt-get install -y git`
* `sudo apt-get install -y curl`
* `sudo apt-get install -y wget`
* `sudo apt-get install -y python2`
* `sudo apt-get install -y python`
* `sudo apt-get install -y openjdk-8-jre-headless`
* `sudo apt-get install -y lsb-core`

6. Install [.NET Core 3.1 SDK](https://docs.microsoft.com/en-us/dotnet/core/install/linux-ubuntu) using the [working instructions](https://solrevdev.com/2019/12/07/unable-to-locate-package-dotnet-sdk-3.1.html)

* `curl https://packages.microsoft.com/keys/microsoft.asc | sudo apt-key add -`
* `sudo apt-add-repository https://packages.microsoft.com/ubuntu/20.04/prod`
* `sudo apt-get update`
* `sudo apt-get install -y dotnet-sdk-3.1`

7. Install the Chromium [Depot Tools](https://commondatastorage.googleapis.com/chrome-infra-docs/flat/depot_tools/docs/html/depot_tools_tutorial.html#_setting_up), which manage the Chromium project of which WebRtc is a part.

* `cd /home/user`
* `git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git`

8. Add depot tools to the front of the path and append to .bashrc

* `export PATH=/home/user/depot_tools:$PATH`
* `echo "export PATH=/home/user/depot_tools:$PATH" >> ~/.bashrc` [2]

9. Fetch [WebRTC](https://webrtc.github.io/webrtc-org/native-code/development/) into webrtc-checkout. This creates the .gclient and src directory, under which the fork can be checked out.)

* `mkdir webrtc-checkout`
* `cd webrtc-checkout`
* `fetch --nohooks --no-history webrtc`

10. Perform gclient sync. This will create the initial gclient files.

* `gclient sync`

11. Add the Android target OS to the .gclient file and re-sync.

* `cd src`
* `echo "target_os = [ 'android' ]" >> ../.gclient`
* `gclient sync`

12. Install the Android Build Dependencies

*  `build/install-build-deps-android.sh`

13. Fetch the fork over the existing checkout

* `git remote add fork git@github.com:sebjf/webrtc.git`
* `git fetch fork`
* `git checkout fork uclvr-master`

14. Re-sync

* `gclient sync`

15. Enter the Unity directory.

* `cd /home/user/webrtc-checkout/src/sdk/dotnet/unity`

16. Build for (a) Linux or (b) Android

* `dotnet build unity.msbuildproj -property:Target=LinuxX64;`
* `dotnet build unity.msbuildproj -property:Target=Android;`

[1] Newer versions of the JRE are installed on the [ISO](https://ubuntu.com/download/desktop) offered by Canonical.
[2] Todo; stop this actually evaluating whole path into .bashrc