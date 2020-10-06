The WebRtc library itself has been modified (beyond Pixiv's modifications) in the following ways.

1. `AudioDeviceWindowsCore::BuiltInAECIsAvailable()` (audio_device_core_win.cc) has been modified to always return `false`. See [Issue #6](https://github.com/sebjf/webrtc/issues/6).
2. The default audio device for Windows has been changed from `kDefaultCommunicationDevice` to `kDefaultDevice` (commit [ad4aa2f](https://github.com/sebjf/webrtc/commit/ad4aa2ff1bf6526832fac4cb61c46e63636755e6)).
3. The recording channel options `_recChannelsPrioList `for the Windows Core Audio has been changed from `1,2 & 4` to `1 & 2`, as `audio_transport_impl.cc` has an RTC Debug Check that the number of channels is less than or equal to 2.