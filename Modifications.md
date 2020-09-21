The WebRtc code itself has been modified in the following ways.

1. AudioDeviceWindowsCore::BuiltInAECIsAvailable() (audio_device_core_win.cc) has been modified to always return false. See [Issue #6](https://github.com/sebjf/webrtc/issues/6).
 