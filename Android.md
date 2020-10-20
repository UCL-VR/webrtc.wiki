Android only allows changing the Audio Device via the Android API. Most ADM APIs work, but the GetPlayoutDeviceName()/GetRecordingDeviceName() methods issue a Fatal log message, so should not be called.

The application should [switch](https://forum.unity.com/threads/help-please-recording-mode-earpiece-mode-and-not-speaker-mode.462945/) the audio mode to Communication on Android, like so:

`AndroidJavaClass unityPlayer = new AndroidJavaClass("com.unity3d.player.UnityPlayer");
AndroidJavaObject activity = unityPlayer.GetStatic<AndroidJavaObject>("currentActivity");
AndroidJavaObject audioManager = activity.Call<AndroidJavaObject>("getSystemService", "audio");
audioManager.Call("setMode", 3); // 3 is Communication Mode`

