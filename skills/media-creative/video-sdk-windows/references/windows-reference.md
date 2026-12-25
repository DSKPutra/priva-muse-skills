# Zoom Video SDK Windows - API Reference

Source: https://marketplacefront.zoom.us/sdk/custom/windows/

Navigate from the singleton `IZoomVideoSDK` by following return types: entry point → session/helpers → user/rendering objects → devices/chat/callbacks → raw data.

## Entry point: IZoomVideoSDK

```cpp
IZoomVideoSDK* sdk = CreateZoomVideoSDKObj();  // singleton
void DestroyZoomVideoSDKObj();
```

| Method | Returns | Purpose |
|--------|---------|---------|
| `initialize(params)` / `cleanup()` | `ZoomVideoSDKErrors` | Initialize once / tear down |
| `joinSession(context)` | `IZoomVideoSDKSession*` | Join and get session object |
| `leaveSession(end)` | `ZoomVideoSDKErrors` | Leave or end session |
| `isInSession()` | `bool` | In a session? |
| `addListener(delegate)` / `removeListener(delegate)` | `void` | Register/unregister event callbacks |
| `getSessionInfo()` | `IZoomVideoSDKSession*` | Current session |
| `getVideoHelper()` | `IZoomVideoSDKVideoHelper*` | Camera/video control |
| `getAudioHelper()` | `IZoomVideoSDKAudioHelper*` | Mic/speaker control |
| `getShareHelper()` | `IZoomVideoSDKShareHelper*` | Screen sharing |
| `getChatHelper()` | `IZoomVideoSDKChatHelper*` | Chat messaging |
| `getUserHelper()` | `IZoomVideoSDKUserHelper*` | User management |
| `getRecordingHelper()` | `IZoomVideoSDKRecordingHelper*` | Cloud recording |
| `getCmdChannel()` | `IZoomVideoSDKCmdChannel*` | Custom signaling |
| `getSDKVersion()` / `exportLog()` | `const zchar_t*` | SDK version / export log |
| `cleanAllExportedLogs()` | `ZoomVideoSDKErrors` | Delete exported logs |

Further helper getters, same pattern: `getLiveStreamHelper()`, `getPhoneHelper()`, `getLiveTranscriptionHelper()`, `getCRCHelper()`, `getWhiteboardHelper()`, `getSubSessionHelper()`, `getRealTimeMediaStreamsHelper()` (`IZoomVideoSDKRTMSHelper*`), `getIncomingLiveStreamHelper()`, `getAudioSettingHelper()`, `getVideoSettingHelper()`, `getShareSettingHelper()`, `GetAudioDeviceTestHelper()`, `getNetworkConnectionHelper()`.

## Session and core helpers

`IZoomVideoSDKSession` (from `sdk->getSessionInfo()`): `getMyself()` and `getSessionHost()` → `IZoomVideoSDKUser*`; `getRemoteUsers()` → `IVideoSDKVector<IZoomVideoSDKUser*>*`; `getSessionName()`, `getSessionID()`, `getSessionPassword()` → `const zchar_t*`.

`IZoomVideoSDKVideoHelper` controls **your** camera, not remote users' video:

| Method | Returns | Purpose |
|--------|---------|---------|
| `startVideo()` / `stopVideo()` | `ZoomVideoSDKErrors` | Camera on/off |
| `rotateMyVideo(rotation)` | `bool` | Rotate camera output |
| `switchCamera(deviceId)` | `bool` | Change camera device |
| `getCameraList()` | `IVideoSDKVector<IZoomVideoSDKCameraDevice*>*` | Available cameras |
| `getNumberOfCameras()` | `uint32_t` | Camera count |
| `startVideoCanvasPreview(hwnd, aspect, resolution)` | `ZoomVideoSDKErrors` | Preview your video |
| `stopVideoCanvasPreview(hwnd)` | `ZoomVideoSDKErrors` | Stop preview |

`IZoomVideoSDKAudioHelper`: `startAudio()` / `stopAudio()` (connect/disconnect), `muteAudio(user)` / `unmuteAudio(user)`, `selectMic(deviceId, name)` / `selectSpeaker(deviceId, name)` — all `ZoomVideoSDKErrors`; `getMicList()` → `IVideoSDKVector<IZoomVideoSDKMicDevice*>*`, `getSpeakerList()` → `IVideoSDKVector<IZoomVideoSDKSpeakerDevice*>*`.

`IZoomVideoSDKShareHelper`: `startShareScreen(monitorId)`, `startShareWindow(hwnd)`, `stopShare()`, `lockShare(lock)` — all `ZoomVideoSDKErrors`; `isShareLocked()`, `isOtherSharing()` → `bool`.

`IZoomVideoSDKUserHelper` (admin actions, all `bool`): `removeUser(user)` (kick), `makeHost(user)`, `makeManager(user)`, `revokeManager(user)`, `changeName(user, name)`.

`IZoomVideoSDKCmdChannel` (custom signaling, max 60 messages/second): `sendCommand(user, command)`, `sendCommandToAll(command)` → `ZoomVideoSDKErrors`.

`IZoomVideoSDKChatHelper`: `sendChatToAll(message)`, `sendChatToUser(user, message)`, `deleteChatMessage(msgId)` → `ZoomVideoSDKErrors`; `canChatMessageBeDeleted(msgId)` → `bool`. Messages arrive in `onChatNewMessageNotify` as `IZoomVideoSDKChatMessage`: `getMessageID()`, `getContent()` → `const zchar_t*`; `getSendUser()`, `getReceiverUser()` → `IZoomVideoSDKUser*`; `getTimeStamp()` → `time_t`; `isChatToAll()`, `isSelfSend()` → `bool`.

Camera, mic, and speaker devices (`IZoomVideoSDKCameraDevice`, `IZoomVideoSDKMicDevice`, `IZoomVideoSDKSpeakerDevice`) each expose `getDeviceId()` and `getDeviceName()` → `const zchar_t*`, and `isSelectedDevice()` → `bool`.

## Users and rendering

`IZoomVideoSDKUser` (from `session->getMyself()` or callbacks): `getUserID()`, `getUserName()` → `const zchar_t*`; `isHost()`, `isManager()` → `bool`; `GetVideoCanvas()` / `GetShareCanvas()` → `IZoomVideoSDKCanvas*` (SDK-rendered); `GetVideoPipe()` / `GetSharePipe()` → `IZoomVideoSDKRawDataPipe*` (raw YUV frames); `getVideoStatus()` → `ZoomVideoSDKVideoStatus`; `getAudioStatus()` → `ZoomVideoSDKAudioStatus`.

Two rendering approaches:

| Approach | Interface | When to use |
|----------|-----------|-------------|
| Canvas API (recommended) | `IZoomVideoSDKCanvas::subscribeWithView(HWND)` | Standard apps, best quality; SDK renders to your HWND, no YUV conversion |
| Raw data pipe | `IZoomVideoSDKRawDataPipe::subscribe(delegate)` | Custom processing, effects, recording; you render YUV420 yourself |

`IZoomVideoSDKCanvas`: `subscribeWithView(hwnd, aspect, resolution)`, `unSubscribeWithView(hwnd)`, `setAspectMode(aspect)`, `setResolution(resolution)` — all `ZoomVideoSDKErrors`.

```cpp
IZoomVideoSDKCanvas* canvas = user->GetVideoCanvas();
canvas->subscribeWithView(hwnd, ZoomVideoSDKVideoAspect_PanAndScan, ZoomVideoSDKResolution_Auto);
```

`IZoomVideoSDKRawDataPipe`: `subscribe(resolution, delegate)`, `unSubscribe(delegate)` → `ZoomVideoSDKErrors`; `getVideoStatus()` → `ZoomVideoSDKVideoStatus`. Implement `IZoomVideoSDKRawDataPipeDelegate` (`onRawDataFrameReceived(YUVRawDataI420*)`, `onRawDataStatusChanged(RawDataStatus)`) and convert YUV to RGB for GDI/DirectX/OpenGL:

```cpp
IZoomVideoSDKRawDataPipe* pipe = user->GetVideoPipe();
pipe->subscribe(ZoomVideoSDKResolution_720P, myRenderer);
```

`YUVRawDataI420` (I420 frame): `GetYBuffer()` (luminance) / `GetUBuffer()` / `GetVBuffer()` (chrominance) → `char*` planes; `GetStreamWidth()` / `GetStreamHeight()` → `unsigned int`; `GetRotation()` → 0/90/180/270; `GetTimeStamp()` → `unsigned long long`; `CanAddRef()` / `AddRef()` / `Release()` reference counting. `AudioRawData` (16-bit signed PCM): `GetBuffer()` → `char*`, `GetBufferLen()` bytes, `GetSampleRate()` Hz, `GetChannelNum()` (1=mono, 2=stereo). Fuller raw/virtual-device interfaces: detail file below.

`IZoomVideoSDKShareAction` (received in `onUserShareStatusChanged`, controls remote share subscription): `subscribe()`, `unSubscribe()`, `subscribeWithView(hwnd, aspect)`, `unSubscribeWithView(hwnd)` → `ZoomVideoSDKErrors`; `getShareCanvas()` → `IZoomVideoSDKCanvas*`; `getSharePipe()` → `IZoomVideoSDKRawDataPipe*`; `getShareType()` → `ZoomVideoSDKShareType` (screen/window/etc).

## Critical timing: subscribe in onUserVideoStatusChanged, not onUserJoin

Subscribing in `onUserJoin` fails with Error 2 (Internal_Error) because the video may not be ready. Subscribe only once the user's video status reports on, and skip yourself:

```cpp
void onUserVideoStatusChanged(IZoomVideoSDKVideoHelper* helper,
                               IVideoSDKVector<IZoomVideoSDKUser*>* userList) {
    IZoomVideoSDKUser* myself = sdk->getSessionInfo()->getMyself();
    for (int i = 0; i < userList->GetCount(); i++) {
        IZoomVideoSDKUser* user = userList->GetItem(i);
        if (user == myself) continue;
        IZoomVideoSDKRawDataPipe* pipe = user->GetVideoPipe();
        if (pipe && pipe->getVideoStatus().isOn) {
            user->GetVideoCanvas()->subscribeWithView(hwnd, aspect, resolution);
        }
    }
}
```

`ZoomVideoSDKVideoStatus { bool isOn; bool hasSource; }` — `isOn` true: safe to subscribe; false: unsubscribe or skip. `hasSource` false: user has no camera.

Subscribe failures arrive in `onVideoCanvasSubscribeFail` with `ZoomVideoSDKSubscribeFailReason`: 0 None, 1 HasSubscribe1080POr720P, 2 HasSubscribeTwo720P, 3 HasSubscribeExceededLimit, 4 HasSubscribeTwoShare, 5 HasSubscribeVideo1080POr720PAndOneShare, 6 TooFrequentCall. For TooFrequentCall, add `Sleep(200)` between subscribe calls.

Common `ZoomVideoSDKErrors`: 0 Success; 1 Wrong_Usage (method called in wrong state); 2 Internal_Error (video not ready, subscribed too early); 7 Invalid_Parameter (NULL pointer, bad HWND); 8 Call_Too_Frequently (need `Sleep()` between calls). Full error enum: detail file below.

## Initialization and session structs

```cpp
struct ZoomVideoSDKInitParams {
    const zchar_t* domain;              // Required: L"https://zoom.us"
    bool enableLog;
    const zchar_t* logFilePrefix;
    ZoomVideoSDKRawDataMemoryMode videoRawDataMemoryMode;
    ZoomVideoSDKRawDataMemoryMode shareRawDataMemoryMode;
    ZoomVideoSDKRawDataMemoryMode audioRawDataMemoryMode;
    bool enableIndirectRawdata;         // Indirect raw data access
    ZoomVideoSDKExtendParams* extendParams; // { const zchar_t* speakerTestFilePath; ... }
};

struct ZoomVideoSDKSessionContext {
    const zchar_t* sessionName;          // Required
    const zchar_t* sessionPassword;      // Optional
    const zchar_t* userName;             // Required
    const zchar_t* token;                // Required: JWT token
    unsigned int sessionIdleTimeoutMins; // 0 = never timeout, default 40
    bool autoLoadMutliStream;            // Auto-load multiple streams [spelling as in SDK]
    ZoomVideoSDKVideoOption videoOption; // { bool localVideoOn; }
    ZoomVideoSDKAudioOption audioOption; // { bool connect; bool mute; }
    IZoomVideoSDKVideoSource* externalVideoSource;
    IZoomVideoSDKVirtualAudioMic* virtualAudioMic;
    IZoomVideoSDKVirtualAudioSpeaker* virtualAudioSpeaker;
    IZoomVideoSDKVideoSourcePreProcessor* preProcessor;
};
```

## Essential headers

```cpp
#include "zoom_video_sdk_api.h"               // CreateZoomVideoSDKObj, DestroyZoomVideoSDKObj
#include "zoom_video_sdk_interface.h"         // IZoomVideoSDK
#include "zoom_video_sdk_delegate_interface.h" // IZoomVideoSDKDelegate
#include "zoom_video_sdk_def.h"               // Structures, enums
#include "zoom_video_sdk_platform.h"          // Platform definitions
#include "zoom_sdk_raw_data_def.h"            // Raw data types
#include "helpers/zoom_video_sdk_user_helper_interface.h"
#include "helpers/zoom_video_sdk_audio_helper_interface.h"
#include "helpers/zoom_video_sdk_video_helper_interface.h"
#include "helpers/zoom_video_sdk_share_helper_interface.h"
#include "helpers/zoom_video_sdk_chat_helper_interface.h"
#include "helpers/zoom_video_sdk_recording_helper_interface.h"
#include "helpers/zoom_video_sdk_livestream_helper_interface.h"
#include "helpers/zoom_video_sdk_livetranscription_helper_interface.h"
#include "helpers/zoom_video_sdk_cmd_channel_interface.h"
#include "helpers/zoom_video_sdk_phone_helper_interface.h"
#include "helpers/zoom_video_sdk_audio_send_rawdata_interface.h"
#include "helpers/zoom_video_sdk_video_source_helper_interface.h"
#include "zoom_video_sdk_chat_message_interface.h"
#include "zoom_video_sdk_session_info_interface.h"

using namespace ZOOM_VIDEO_SDK_NAMESPACE;  // or USING_ZOOM_VIDEO_SDK_NAMESPACE
```

## Resources

- Official docs: https://developers.zoom.us/docs/video-sdk/windows/
- API reference: https://marketplacefront.zoom.us/sdk/custom/windows/
- Sample code: https://github.com/zoom/videosdk-windows-rawdata-sample
- C# .NET sample: https://github.com/zoom/videosdk-windows-dotnet-quickstart
- Dev forum: https://devforum.zoom.us

## Detail Files

- `~/workspace/custom-skills/video-sdk-windows/references/windows-class-list.md` — every SDK class by category (core, raw data, virtual devices, senders, helpers, settings, devices, streaming, subsessions, file transfer, handlers, canvas) plus `IVirtualBackgroundItem` methods. Open with `muse.read` when looking up a class outside the core flow above.
- `~/workspace/custom-skills/video-sdk-windows/references/windows-structs-enums.md` — statistics/status/share/file-transfer/misc structs and full enumerations (`ZoomVideoSDKErrors`, resolution, recording, memory mode, leave reason, transcription, network). Open with `muse.read` for a struct or enum value not shown above.
- `~/workspace/custom-skills/video-sdk-windows/references/windows-raw-virtual-interfaces.md` — full `AudioRawData`, `YUVRawDataI420`, and pipe-delegate definitions, plus virtual mic/speaker, video/share source and sender interfaces for injecting raw media. Open with `muse.read` when capturing or sending raw audio/video/share.
- `~/workspace/custom-skills/video-sdk-windows/references/delegate-methods.md` — complete `IZoomVideoSDKDelegate` callback list and copy-ready template. Open with `muse.read` when implementing the delegate.
