# API description

## Register the sdk callback event

### MTPushEngagelab.onMTCommonReceiver （Both android/ios support）

Register the sdk callback event

#### Parameter Description
- dataAll:Returned event data
  - dataAll.event_name:  event type
    - android:
      - "onNotificationStatus":callback for application notification switch status , the content type is boolean, true means open, false means closed
      - "onConnectStatus":callback for tcp connection status , content type is boolean, true means connected
      - "onNotificationArrived": Notification delivery callback, the content is the notification message body
      - "onNotificationClicked":Notification click callback, the content is the notification message body
      - "onNotificationDeleted":Notification deletion callback, the content is the notification message body
      - "onCustomMessage":Custom message callback, the content is the custom message body
      - "onPlatformToken":Manufacturer token message callback, the content is the manufacturer token message body
      - "onCommandResult":Generic command result callback. Xiaomi channel subscription results are returned through this event
    - ios:
      - "willPresentNotification":Callback for notification arrival, the content is the notification message body
      - "didReceiveNotificationResponse":Notification click callback, the content is the notification message body
      - "networkDidReceiveMessage":The callback of the custom message, the content is the message body of the custom message
  - dataAll.event_data: content

For `onCommandResult`, `event_data` is a JSON string. A Xiaomi channel subscription result contains:

- `cmd`: Always `2012`
- `errorCode`: Xiaomi's overall result code. `0` means the dialog was displayed and the user's operation result was returned; it does not mean every channel was subscribed successfully
- `msg`: Result description; currently usually an empty string for this command
- `extra`: Fields returned by the Xiaomi SDK, plus `subscribe_code` (same as `errorCode`) and `platform` (`1` for Xiaomi)

`errorCode` values:

|Value|Description|
|:--:|---|
|`0`|The dialog was displayed and the user operation result was returned|
|`-100`|The current version does not support the feature|
|`-200`|Authentication failed|
|`-300`|The app is not in the foreground or the screen is off|
|`-400`|Another subscription request is being processed|
|`-500`|Xiaomi frequency control was triggered|
|`-600`|Invalid parameters|
|`-700`|The user cancelled|
|`-800`|Notification permission is unavailable|
|`-900`|Unknown error|
|`-10000`|Xiaomi Push registration has not completed|
|`-2147483648`|An exception occurred while calling the Xiaomi SDK|

When `errorCode` is `0`, `extra.open_channel_result`, when supplied by the Xiaomi system service, is a JSON string containing each channel's result. Per-channel `code` values are: `100` created successfully, `-100` creation failed, `-200` rejected by the user, `-300` already created and enabled, `-400` already created but disabled, and `-500` invalid channel.


#### example

```js
document.addEventListener('MTPushEngagelab.onMTCommonReceiver', function (dataAll) {
  $("#notificationType").html(dataAll.event_name);
  $("#messageResult").html(JSON.stringify(dataAll.event_data));
  $("#messageResultAll").html("<br/>"+$("#messageResultAll").text() +"<br/>"+ JSON.stringify(dataAll));
}, false)
```

## Subscribe to Xiaomi message channels (Android only)

### requestSubscribeChannelAndroid

Requests subscription to one or more Xiaomi message channels. This feature currently supports only the Xiaomi
channel. The result is returned as an `onCommandResult` event through
`MTPushEngagelab.onMTCommonReceiver`.
See the [EngageLab Android SDK requestSubscribeChannel documentation](https://www.engagelab.com/zh_CN/docs/app-push/developer-guide/client-sdk-reference/android-sdk/sdk-api-guide#requestsubscribechannel) for the native behavior and limits.

#### Interface definition

```js
window.cordova.plugins.MTPushEngagelab.requestSubscribeChannelAndroid(channelIds)
```

#### Parameters

- `channelIds`: `string[]`, subscription channel IDs created in the Xiaomi Push console. At most three IDs can be passed per call; Xiaomi discards additional entries

#### Frequency limits

- The subscription dialog can be requested at most once every 30 seconds
- The same channel can be requested at most twice per month; exceeding this limit returns `-500`

#### Code example

```js
document.addEventListener('MTPushEngagelab.onMTCommonReceiver', function (dataAll) {
  if (dataAll.event_name === 'onCommandResult') {
    const result = typeof dataAll.event_data === 'string'
      ? JSON.parse(dataAll.event_data)
      : dataAll.event_data;
    if (result.cmd === 2012) {
      console.log('Subscription result', result.errorCode, result.extra);
      if (result.errorCode === 0 && result.extra.open_channel_result) {
        console.log('Per-channel results', JSON.parse(result.extra.open_channel_result));
      }
    }
  }
}, false);

window.cordova.plugins.MTPushEngagelab.requestSubscribeChannelAndroid([
  'channel_id_1',
  'channel_id_2'
]);
```

## Setup

### init （both android/ios support）

Initialize sdk

#### Interface definition

```js
window.cordova.plugins.MTPushEngagelab.init();
```

## Turn on Debug mode

### configDebugMode （both android/ios support）

Set whether to turn on debug mode. When debug mode is turned on, a detailed log will be printed.

#### Interface definition

```js
window.cordova.plugins.MTPushEngagelab.configDebugMode(enable)
```

#### Parameter Description

- enable: Whether to turn on debugging mode, true means debugging mode, false does not

#### code example

```js
window.cordova.plugins.MTPushEngagelab.configDebugMode(true)
```

## Turn on voice broadcast

### setEnablePushTextToSpeech （both android/ios support）

To set whether to enable voice broadcast.

android: you just need to call this api.

iOS：you also need to call setAppGroupId: and some other configuration is required in the native project. 
1. You should [enable AppGroups capability](https://www.engagelab.com/docs/app-push/client-sdk-reference/ios-sdk/ios-certificate-setting-guide#enable-appgroups-capability)
2. Create a new Target and select Notification Service Extension. You can define the Target name yourself.
3. In the main project, select Signing&Capabilities, click +Capablitity, and select App Groups. Then select the + sign in the App Groups item and configure your appGroupId.
4. In Notification Service Extension, repeat the steps in step 3.
5. In Notification Service Extension,You need to configure a few lines of code. Please check [voice-broadcasting-feature](https://www.engagelab.com/docs/app-push/client-sdk-reference/ios-sdk/sdk-api-guide#voice-broadcasting-feature-1) for details.

#### Interface definition

```js
// android
window.cordova.plugins.MTPushEngagelab.setEnablePushTextToSpeech(enable)

// ios
window.cordova.plugins.MTPushEngagelab.setAppGroupId("your app group id");
window.cordova.plugins.MTPushEngagelab.setEnablePushTextToSpeech(enable)
```

#### Parameter Description

- enable: true means open, false means close, the default is false

#### code example

```js
window.cordova.plugins.MTPushEngagelab.configDebugMode(true)
```

## Get RegistrationID （both android/ios support）

### getRegistrationId

RegistrationID :
Get the registrationId of the current device, which can be used for push

#### Interface definition

```js
window.cordova.plugins.MTPushEngagelab.getRegistrationId(successCallback)
```

#### return value

Call this API to get the RegistrationID which returned by the Engagelab server only if the application is successfully registered, otherwise an empty string is returned.

#### code example

```js
window.cordova.plugins.MTPushEngagelab.getRegistrationId(function(rId) {
  console.log("MTPushEngagelab:registrationID is " + rId)
})
```

## Data Collection Control (Android only)

### setThirdConfig

**Android only.** Call `setThirdConfig(thirdConfig, successCallback, errorCallback)` on each application launch before `init()`. This method does nothing on iOS. The optional success callback indicates that the configuration call finished, independently of vendor registration.

| Vendor | Optional object keys | Value prefix |
| --- | --- | --- |
| Xiaomi | `XIAOMI_APPID`, `XIAOMI_APPKEY` | `MI-` |
| Meizu | `MEIZU_APPID`, `MEIZU_APPKEY` | `MZ-` |
| OPPO | `OPPO_APPID`, `OPPO_APPKEY`, `OPPO_APPSECRET` | `OP-` |

Provide complete groups with nonempty string values. The SDK uses a valid code-configured group first, otherwise it uses all values of that vendor from `AndroidManifest.xml` (generated from plugin variables). Vendor groups are independent. An empty object uses the manifest settings for every vendor. Configure before any native SDK initialization as well.

```javascript
const push = window.cordova.plugins.MTPushEngagelab;
push.setThirdConfig({
  XIAOMI_APPID: "MI-your-xiaomi-app-id",
  XIAOMI_APPKEY: "MI-your-xiaomi-app-key",
  MEIZU_APPID: "MZ-your-meizu-app-id",
  MEIZU_APPKEY: "MZ-your-meizu-app-key",
  OPPO_APPID: "OP-your-oppo-app-id",
  OPPO_APPKEY: "OP-your-oppo-app-key",
  OPPO_APPSECRET: "OP-your-oppo-app-secret"
}, () => push.init());
```

### setCollectControl

Set data collection control parameters

#### Interface definition

```js
window.cordova.plugins.MTPushEngagelab.setCollectControl(control)
```

#### Parameters

- control: Object containing collection control parameters
  - gaid: Boolean - Whether to collect GAID (Google Advertising ID), default is true
  - aid: Boolean - Whether to collect AID (AndroidId), default is true

#### code example

```js
// Disable GAID and AID collection
window.cordova.plugins.MTPushEngagelab.setCollectControl({
  gaid: false,
  aid: false
});
```

### requestVivoSubscribeChannelAndroid

Android only. Requires EngageLab SDK 5.5.3, the vivo channel package 5.5.3 (vivo Push SDK 4.1.7.0_517), and an Android 10+ vivo device supporting the subscription dialog. After SDK initialization and notification permission approval, call from a foreground button handler with 1–3 nonempty vivo **notification channel IDs**, not template IDs. Calls on non-vivo devices are ignored without a subscription-result event.

Final results use the existing command callback with `cmd = 2013`; Xiaomi subscription remains `2012`. Native fields `cmd`, `errorCode`, `msg`, and `extra` are preserved. `extra` contains `vivo_subscribe_result`, `platform`, `subscribe_code`, `operate_result`, and the JSON string `channel_operations`. Each channel keeps the vendor fields `channelId` and `operation` (`1`: allowed, `2`: denied). Request dispatch success or `errorCode=0` alone does not mean every channel was authorized; inspect each channel result.

A concurrent request returns `6050`; the SDK timeout returns `6002`. After a timeout or an ambiguous dispatch failure following a vendor request, later vendor terminal results cannot be attributed safely and are discarded for the rest of the process. Retries can also time out; restart the process to restore terminal-result handling.

Read `onMTCommonReceiver` events named `onCommandResult`; parse the JSON string `event_data`. The success callback acknowledges dispatch only.

```js
window.cordova.plugins.MTPushEngagelab.requestVivoSubscribeChannelAndroid(
  ['your_vivo_channel_id'],
  () => console.log('Request dispatched; wait for cmd 2013'),
  error => console.error(error)
);
```
