# Zoom Video SDK Windows - API Reference

**Source**: https://marketplacefront.zoom.us/sdk/custom/windows/

No SDK version is stated here, so verify signatures and enum values against the installed SDK headers. Known inconsistency: the Canvas example below uses `ZoomVideoSDKResolution_Auto`, but the documented Resolution enum lists only 90P, 180P, 360P, 720P, 1080P; the aspect-mode enum (e.g. `ZoomVideoSDKVideoAspect_PanAndScan`) is used but not defined here.

## API Hierarchy (5 Levels Deep)

Navigate from the singleton entry point through 5 levels of objects: start from `IZoomVideoSDK` and follow return types. `CreateZoomVideoSDKObj()` returns `IZoomVideoSDK*`; `DestroyZoomVideoSDKObj()` destroys it.

### Level 1: Entry Point (Singleton) — `IZoomVideoSDK`

| Method | Returns | Purpose |
|--------|---------|---------|
| `initialize(params)` | `ZoomVideoSDKErrors` | Initialize SDK (call once) |
| `cleanup()` | `ZoomVideoSDKErrors` | Clean up SDK |
| `joinSession(context)` | `IZoomVideoSDKSession*` | Join and get session object |
| `leaveSession(end)` | `ZoomVideoSDKErrors` | Leave or end session |
| `isInSession()` | `bool` | In a session? |
| `addListener(delegate)` / `removeListener(delegate)` | `void` | Register / unregister event callbacks |
| `getSessionInfo()` | `IZoomVideoSDKSession*` | Get current session |
| `getVideoHelper()` | `IZoomVideoSDKVideoHelper*` | Camera/video control |
| `getAudioHelper()` | `IZoomVideoSDKAudioHelper*` | Mic/speaker control |
| `getShareHelper()` | `IZoomVideoSDKShareHelper*` | Screen sharing |
| `getChatHelper()` | `IZoomVideoSDKChatHelper*` | Chat messaging |
| `getUserHelper()` | `IZoomVideoSDKUserHelper*` | User management |
| `getRecordingHelper()` | `IZoomVideoSDKRecordingHelper*` | Cloud recording |
| `getCmdChannel()` | `IZoomVideoSDKCmdChannel*` | Custom signaling |
| `getSDKVersion()` / `exportLog()` | `const zchar_t*` | Version / exported log |
| `cleanAllExportedLogs()` | `ZoomVideoSDKErrors` | Delete exported logs |

Further getters exist for live-stream, phone, live-transcription, CRC, whiteboard, subsession, RTMS, incoming-live-stream, network-connection, and audio/video/share-setting and audio-device-test helpers; see the full signature in `windows-api-catalog.md`.

Initialization (`ZoomVideoSDKInitParams`): `domain` is required (`L"https://zoom.us"`); also `enableLog`, `logFilePrefix`, raw-data memory modes for video/share/audio, `enableIndirectRawdata`, `extendParams`. Session join (`ZoomVideoSDKSessionContext`): `sessionName`, `userName`, and `token` (JWT) are required, `sessionPassword` optional; `sessionIdleTimeoutMins` 0 = never timeout, default 40; `videoOption.localVideoOn`, `audioOption.connect` / `audioOption.mute`, plus optional external video source, virtual mic/speaker, and preprocessor. Full struct fields are in `windows-api-catalog.md`.

### Level 2: Core Helpers & Session

#### IZoomVideoSDKSession
Get via `sdk->getSessionInfo()`.

| Method | Returns | Purpose |
|--------|---------|---------|
| `getMyself()` | `IZoomVideoSDKUser*` | Current user object |
| `getRemoteUsers()` | `IVideoSDKVector<IZoomVideoSDKUser*>*` | All remote users |
| `getSessionName()` | `const zchar_t*` | Session name |
| `getSessionID()` | `const zchar_t*` | Unique session ID |
| `getSessionPassword()` | `const zchar_t*` | Session password |
| `getSessionHost()` | `IZoomVideoSDKUser*` | Host user |

#### IZoomVideoSDKVideoHelper
Controls YOUR camera. Does NOT control remote users' video.

| Method | Returns | Purpose |
|--------|---------|---------|
| `startVideo()` / `stopVideo()` | `ZoomVideoSDKErrors` | Turn your camera on / off |
| `rotateMyVideo(rotation)` | `bool` | Rotate camera output |
| `switchCamera(deviceId)` | `bool` | Change camera device |
| `getCameraList()` | `IVideoSDKVector<IZoomVideoSDKCameraDevice*>*` | Available cameras |
| `getNumberOfCameras()` | `uint32_t` | Camera count |
| `startVideoCanvasPreview(hwnd, aspect, resolution)` | `ZoomVideoSDKErrors` | Preview your video |
| `stopVideoCanvasPreview(hwnd)` | `ZoomVideoSDKErrors` | Stop preview |

#### IZoomVideoSDKAudioHelper

| Method | Returns | Purpose |
|--------|---------|---------|
| `startAudio()` / `stopAudio()` | `ZoomVideoSDKErrors` | Connect to / disconnect audio |
| `muteAudio(user)` / `unmuteAudio(user)` | `ZoomVideoSDKErrors` | Mute / unmute a user |
| `getMicList()` | `IVideoSDKVector<IZoomVideoSDKMicDevice*>*` | Available mics |
| `getSpeakerList()` | `IVideoSDKVector<IZoomVideoSDKSpeakerDevice*>*` | Available speakers |
| `selectMic(deviceId, name)` / `selectSpeaker(deviceId, name)` | `ZoomVideoSDKErrors` | Select mic / speaker |

#### IZoomVideoSDKShareHelper

| Method | Returns | Purpose |
|--------|---------|---------|
| `startShareScreen(monitorId)` | `ZoomVideoSDKErrors` | Share a monitor |
| `startShareWindow(hwnd)` | `ZoomVideoSDKErrors` | Share a window |
| `stopShare()` | `ZoomVideoSDKErrors` | Stop sharing |
| `isShareLocked()` | `bool` | Check if locked |
| `lockShare(lock)` | `ZoomVideoSDKErrors` | Lock sharing |
| `isOtherSharing()` | `bool` | Someone else sharing? |

### Level 3: User & Rendering Objects

#### IZoomVideoSDKUser
A participant; get from `session->getMyself()`, `getRemoteUsers()`, or callbacks.

| Method | Returns | Purpose |
|--------|---------|---------|
| `getUserID()` / `getUserName()` | `const zchar_t*` | Unique user ID / display name |
| `isHost()` / `isManager()` | `bool` | Is session host / manager? |
| `GetVideoCanvas()` | `IZoomVideoSDKCanvas*` | **SDK-rendered video** |
| `GetVideoPipe()` | `IZoomVideoSDKRawDataPipe*` | **Raw YUV frames** |
| `GetShareCanvas()` | `IZoomVideoSDKCanvas*` | SDK-rendered share |
| `GetSharePipe()` | `IZoomVideoSDKRawDataPipe*` | Raw share frames |
| `getVideoStatus()` | `ZoomVideoSDKVideoStatus` | Video on/off state |
| `getAudioStatus()` | `ZoomVideoSDKAudioStatus` | Audio mute state (`isMuted`, `isAudioConnected`, `audioType`) |

#### IZoomVideoSDKCanvas (SDK Rendering)
Let the SDK render video directly to your HWND. **Recommended for most apps.**

| Method | Returns | Purpose |
|--------|---------|---------|
| `subscribeWithView(hwnd, aspect, resolution)` | `ZoomVideoSDKErrors` | Start rendering to HWND |
| `unSubscribeWithView(hwnd)` | `ZoomVideoSDKErrors` | Stop rendering |
| `setAspectMode(aspect)` | `ZoomVideoSDKErrors` | Change aspect ratio |
| `setResolution(resolution)` | `ZoomVideoSDKErrors` | Change resolution |

#### IZoomVideoSDKRawDataPipe (Raw YUV Access)
Get raw YUV420 frames for custom processing.

| Method | Returns | Purpose |
|--------|---------|---------|
| `subscribe(resolution, delegate)` | `ZoomVideoSDKErrors` | Start receiving frames |
| `unSubscribe(delegate)` | `ZoomVideoSDKErrors` | Stop receiving |
| `getVideoStatus()` | `ZoomVideoSDKVideoStatus` | Check if video is on |

#### IZoomVideoSDKShareAction
Received in `onUserShareStatusChanged`; controls remote share subscription.

| Method | Returns | Purpose |
|--------|---------|---------|
| `subscribe()` / `unSubscribe()` | `ZoomVideoSDKErrors` | Subscribe / unsubscribe to share |
| `subscribeWithView(hwnd, aspect)` | `ZoomVideoSDKErrors` | Render share to HWND |
| `unSubscribeWithView(hwnd)` | `ZoomVideoSDKErrors` | Stop rendering |
| `getShareCanvas()` | `IZoomVideoSDKCanvas*` | Get share canvas |
| `getSharePipe()` | `IZoomVideoSDKRawDataPipe*` | Get raw share pipe |
| `getShareType()` | `ZoomVideoSDKShareType` | Screen/window/etc |

### Level 4: Devices, Chat & Callbacks

Camera, mic, and speaker devices (`IZoomVideoSDKCameraDevice`, `IZoomVideoSDKMicDevice`, `IZoomVideoSDKSpeakerDevice`) each expose `getDeviceId()` and `getDeviceName()` (`const zchar_t*`) and `isSelectedDevice()` (`bool`). `IVirtualBackgroundItem` exposes `getImageFilePath()` and `getImageName()` (`const zchar_t*`), `getType()` (`ZoomVideoSDKVirtualBackgroundDataType`), and `isSelected()` (`bool`).

#### IZoomVideoSDKChatHelper

| Method | Returns | Purpose |
|--------|---------|---------|
| `sendChatToAll(message)` | `ZoomVideoSDKErrors` | Broadcast message |
| `sendChatToUser(user, message)` | `ZoomVideoSDKErrors` | Private message |
| `canChatMessageBeDeleted(msgId)` | `bool` | Check delete permission |
| `deleteChatMessage(msgId)` | `ZoomVideoSDKErrors` | Delete a message |

`IZoomVideoSDKChatMessage` (received in `onChatNewMessageNotify`): `getMessageID()` and `getContent()` (`const zchar_t*`), `getSendUser()` and `getReceiverUser()` (`IZoomVideoSDKUser*`), `getTimeStamp()` (`time_t`), `isChatToAll()` and `isSelfSend()` (`bool`).

#### IZoomVideoSDKDelegate
Register with `addListener`. Callback groups: session (join/leave/error/password), user (join/leave/host/manager/name), video status and spotlight, audio status and active audio, raw audio (mixed/one-way/shared), share, chat, command channel, recording and host-ask-unmute, live stream, live transcription, phone, camera control, remote control, multi-camera, devices, network/proxy/SSL, CRC, canvas subscribe-fail, annotation, file transfer, alpha channel, and incoming live stream. Every callback signature is in `delegate-methods.md` (see Detail Files); the timing-critical ones are covered below.

### Level 5: Raw Data & Utilities

`IZoomVideoSDKRawDataPipeDelegate`: implement `onRawDataFrameReceived(YUVRawDataI420* data)` and `onRawDataStatusChanged(RawDataStatus status)` (`RawData_On` / `RawData_Off`) to receive raw frames.

`YUVRawDataI420` (I420 frame): `GetYBuffer()` (luminance), `GetUBuffer()` and `GetVBuffer()` (chrominance), all `char*`; `GetStreamWidth()` / `GetStreamHeight()` and `GetRotation()` (0, 90, 180, 270), all `unsigned int`; `GetTimeStamp()` (`unsigned long long`); and reference counting `CanAddRef()` / `AddRef()` / `Release()`. `AudioRawData` (PCM 16-bit signed): `GetBuffer()` (`char*`), `GetBufferLen()` (bytes), `GetSampleRate()` (Hz), `GetChannelNum()` (1=mono, 2=stereo). Fuller member lists (alpha buffer, source ID, timestamps) are in `windows-raw-and-enums.md`.

#### IZoomVideoSDKUserHelper
Admin actions, all returning `bool`: `removeUser(user)` (kick), `makeHost(user)`, `makeManager(user)`, `revokeManager(user)`, `changeName(user, name)`.

#### IZoomVideoSDKCmdChannel
Custom signaling, max 60 messages/second: `sendCommand(user, command)` and `sendCommandToAll(command)`, both returning `ZoomVideoSDKErrors`. Receive via `onCommandReceived`; connection result via `onCommandChannelConnectResult`.

## Critical Timing Rules

### Subscribe in onUserVideoStatusChanged, NOT onUserJoin

Subscribing in `onUserJoin` causes Error 2 (Internal_Error) because the video may not be ready yet. Wait for `onUserVideoStatusChanged`, skip yourself, and check the pipe's video status before subscribing:

```cpp
void onUserVideoStatusChanged(IZoomVideoSDKVideoHelper* helper,
                               IVideoSDKVector<IZoomVideoSDKUser*>* userList) {
    IZoomVideoSDKUser* myself = sdk->getSessionInfo()->getMyself();
    for (int i = 0; i < userList->GetCount(); i++) {
        IZoomVideoSDKUser* user = userList->GetItem(i);
        if (user == myself) continue;  // Skip self
        IZoomVideoSDKRawDataPipe* pipe = user->GetVideoPipe();
        if (pipe && pipe->getVideoStatus().isOn) {
            user->GetVideoCanvas()->subscribeWithView(hwnd, aspect, resolution);
        }
    }
}
```

### Video Status Structure

```cpp
struct ZoomVideoSDKVideoStatus {
    bool isOn;      // true = video is transmitting; safe to subscribe
    bool hasSource; // true = camera is available
};
```

`isOn == false` → unsubscribe or skip. `hasSource == false` → user has no camera.

### Subscribe Fail Reasons (onVideoCanvasSubscribeFail)

`ZoomVideoSDKSubscribeFailReason`: `None` = 0, `HasSubscribe1080POr720P` = 1, `HasSubscribeTwo720P` = 2, `HasSubscribeExceededLimit` = 3, `HasSubscribeTwoShare` = 4, `HasSubscribeVideo1080POr720PAndOneShare` = 5, `TooFrequentCall` = 6 (all prefixed `ZoomVideoSDKSubscribeFailReason_`). For `TooFrequentCall`, add `Sleep(200)` between subscribe calls.

### SDK Error Codes Quick Reference

| Code | Name | Common Cause |
|------|------|--------------|
| 0 | Success | - |
| 1 | Wrong_Usage | Calling method in wrong state |
| 2 | Internal_Error | Video not ready, subscribe too early |
| 7 | Invalid_Parameter | NULL pointer, bad HWND |
| 8 | Call_Too_Frequently | Need Sleep() between calls |

Full error enum (auth 1001–1005, session 3001–3011, audio 4001–4002, video 5001–5002, share 6001–6005, multi-stream 7001) is in `windows-raw-and-enums.md`.

## Two Rendering Approaches

| Approach | Interface | When to Use |
|----------|-----------|-------------|
| **Canvas API** | `IZoomVideoSDKCanvas::subscribeWithView(HWND)` | Standard apps, best quality |
| **Raw Data Pipe** | `IZoomVideoSDKRawDataPipe::subscribe(delegate)` | Custom processing, effects, recording |

Canvas (recommended) — the SDK renders directly to your window, no YUV conversion needed:

```cpp
IZoomVideoSDKCanvas* canvas = user->GetVideoCanvas();
canvas->subscribeWithView(hwnd, ZoomVideoSDKVideoAspect_PanAndScan, ZoomVideoSDKResolution_Auto);
```

Raw pipe (advanced) — you receive YUV420 frames and must convert YUV to RGB and render them yourself (GDI/DirectX/OpenGL):

```cpp
IZoomVideoSDKRawDataPipe* pipe = user->GetVideoPipe();
pipe->subscribe(ZoomVideoSDKResolution_720P, myRenderer); // myRenderer : IZoomVideoSDKRawDataPipeDelegate
```

## Essential Headers

```cpp
// Core headers
#include "zoom_video_sdk_api.h"              // CreateZoomVideoSDKObj, DestroyZoomVideoSDKObj
#include "zoom_video_sdk_interface.h"        // IZoomVideoSDK
#include "zoom_video_sdk_delegate_interface.h" // IZoomVideoSDKDelegate
#include "zoom_video_sdk_def.h"              // Structures, enums
#include "zoom_video_sdk_platform.h"         // Platform definitions
#include "zoom_sdk_raw_data_def.h"           // Raw data types

// Helper headers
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

// Message interfaces
#include "zoom_video_sdk_chat_message_interface.h"
#include "zoom_video_sdk_session_info_interface.h"

// Namespace
using namespace ZOOM_VIDEO_SDK_NAMESPACE;
// Or use macro
USING_ZOOM_VIDEO_SDK_NAMESPACE
```

## Additional Resources

- **Official Docs**: https://developers.zoom.us/docs/video-sdk/windows/
- **Sample Code**: https://github.com/zoom/videosdk-windows-rawdata-sample
- **Dev Forum**: https://devforum.zoom.us
- **C# .NET Sample**: https://github.com/zoom/videosdk-windows-dotnet-quickstart

## Detail Files

- `~/workspace/custom-skills/video-sdk/windows/references/windows-api-catalog.md` — complete class list (core, raw data, virtual devices, senders, helpers, settings, devices, streaming, subsessions, file transfer, handlers, canvas/actions), all structures (init, session context, statistics, live-stream, share, file-transfer, misc), and the full `IZoomVideoSDK` signature with factory functions. Open with `muse.read` when you need a class, struct field, or getter not listed above.
- `~/workspace/custom-skills/video-sdk/windows/references/windows-raw-and-enums.md` — full raw-data interfaces (`AudioRawData`, `YUVRawDataI420`, pipe delegate), virtual-device interfaces (virtual mic/speaker, video/share sources and senders), and full enumerations (errors, resolution, recording, memory mode, leave reason, transcription, network). Open with `muse.read` for raw-data injection/capture or an exact enum value.
- `~/workspace/custom-skills/video-sdk/windows/references/delegate-methods.md` — every `IZoomVideoSDKDelegate` callback signature. Open with `muse.read` when implementing the delegate.
