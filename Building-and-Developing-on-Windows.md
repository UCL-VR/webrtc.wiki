# Building the Visual Studio Project

In the src directory give the command `gn gen --ide=vs out\Default`. This will create the `sln` in `out/Default`, which can be used to attach the debugger to a running process.

The webrtc managed `csproj` can be added to the solution by using the `Add Existing Item` command.