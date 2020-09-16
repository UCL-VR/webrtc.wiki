# Windows

## Default Devices

Whether a specific or the default device is used is determined by the `audio_device_core_win.cc` `_usingOutputDeviceIndex` flag. If set, the indexed device from `IMMDeviceEnumerator::EnumAudioEndpoints` is chosen, otherwise the default device is chosen with [IMMDeviceEnumerator::GetDefaultAudioEndpoint](https://docs.microsoft.com/en-us/windows/win32/api/mmdeviceapi/nf-mmdeviceapi-immdeviceenumerator-getdefaultaudioendpoint).

The flag is set after a call to `SetPlayoutDevice()`/`SetRecordingDevice()`.

