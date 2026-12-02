# 原生功能完整说明

这份文档说明基础网页套壳之外的全部原生增强能力。每一项都需要 Swift、网页调用、系统权限和真机测试同时完成，不是打开一个开关就会自动出现。

所有示例均为占位符：网站 `https://app.example.com`、Bundle ID `com.example.webshell`、Handler `nativeSomething`、API `/api/example/...`。不要把真实 token、密码、坐标或私有接口写进公开仓库。

## 共用桥接规则

网页通过 WebKit message handler 调用 Swift：

```js
const bridge = window.webkit?.messageHandlers?.nativeExample;
if (bridge) {
  const result = await bridge.postMessage({ cmd: 'ping' });
}
```

所有桥都应在 `CAPBridgeViewController.webView(with:configuration:)` 中、`super.webView(...)` 之前安装；不覆盖 Capacitor 的 navigationDelegate/uiDelegate；使用 weak proxy；验证 cmd、字段类型、长度、URL scheme/host/path；UI 回主线程；不记录敏感值；页面提供 Safari 降级。

统一返回 `{ "ok": true }` 或 `{ "ok": false, "error": "stable_error_code" }`。

## 1. Keychain 登录续存

用途：sessionStorage token 在 App 完全关闭后可能丢失。原生层把 token 镜像到 Keychain，并在下次文档加载前恢复。

实施：

1. 新建 KeychainTokenStore.swift，使用 Security framework；
2. 登录 token 使用 `kSecAttrAccessibleWhenUnlockedThisDeviceOnly`；
3. 新建 AuthSessionBridge.swift；
4. 用 WKUserScript 在 document start 注入；
5. 注入脚本先检查确切 origin；
6. 监听目标 storage key 的 setItem/removeItem；
7. 页面隐藏和退出登录时同步；
8. 在主 WebView controller 安装；
9. Swift 文件加入 App target Compile Sources。

真机测试登录、划掉 App、重开、退出登录、再次重开。若网站已有安全 HttpOnly Cookie，优先使用 Cookie。token 注入用 JSON 编码，禁止打印。

## 2. 同源系统下载

页面捕获 `a[download]`，用 `new URL(...)` 解析；JS 先比较确切 origin，Swift 再比较 http/https 和确切 host，通过后调用 UIApplication.open。

不能用字符串前缀判断，`app.example.com.attacker.test` 可能通过错误检查。真机测试 PDF、图片、普通文件。

## 3. 保存站内图片到照片库

需要 Photos、UIKit、`NSPhotoLibraryAddUsageDescription`。

页面只传相对路径；原生只允许固定目录和安全文件名，拒绝 `..` 和完整 URL，限制超时与字节数，验证 HTTP 200 和图片格式，再请求 Photos add-only 权限并用 PHAssetCreationRequest 保存原始字节。保存原始字节才能保留 GIF 动画。

## 4. 超大本地视频

需要 UniformTypeIdentifiers、UIDocumentPickerViewController、WKURLSchemeHandler。

流程：Document Picker 只选 movie，`asCopy: false` 原地打开，获取 security-scoped resource，注册 `localfilm://film/<随机 id>`，按 Range 分块读。支持 `bytes=a-b`、`bytes=a-`、`bytes=-n`；部分返回 206，越界返回 416；WebKit stop 后停止；只保留最近一到两个文件；CORS 只允许自己的 origin。

真机测试大文件拖动、键盘、锁屏、取消、iCloud 文件和连续换片。

## 5. 原生定位、到访和地理围栏

需要 CoreLocation、Security、When In Use 与 Always 用途说明。建议命令：status、enable、disable、rememberHere。

组合 significant location changes、CLVisit、CLCircularRegion 和前台新鲜定位。丢弃旧 fix，限制上报频率，围栏约 100 米起步，限制地点数量和名称；disable 时停止监控并删除凭证；服务端鉴权和限流。公开仓库禁止真实家庭/学校/公司坐标。定位不是急救或秒级 GPS。

## 6. 原生后台通话音频

需要 AVFoundation、麦克风用途说明、`UIBackgroundModes: audio`。

建议命令：

| 命令 | 作用 |
| --- | --- |
| start | 启动音频会话和麦克风 |
| stop | 停止并清理 |
| beginSegment | 开始录制 m4a |
| endSegment | 返回音频、MIME、时长 |
| play | 播放音频 |
| stopPlayback | 停止播放 |
| mute | 静音 |
| reassert | 相机改动音频后恢复 |

使用 playAndRecord + voiceChat、扬声器/蓝牙、Voice Processing；监听 route、interruption、engine config change；重建次数设上限。相机关闭自动音频配置且不添加麦克风。

真机测试锁屏、切 App、耳机、系统电话、通话中开相机、拒绝权限和第二次通话。

## 7. CallKit 系统通话

实现系统去电、App 运行时来电、锁屏静音挂断、真电话打断、最近通话和音视频标记。

关键：创建 CXProvider，发 CXStartCallAction，等待 `provider(_:didActivate:)` 后再启动 AVAudioEngine；处理 deactivate、超时和降级；同时只允许一个通话；回拨等待网页和登录就绪；call/invite id 去重。

没有 PushKit/VoIP push 时，App 完全关闭后不能被服务端凭空唤醒来电。

## 8. 通话实时字幕

需要 Speech 与语音识别用途说明。使用 SFSpeechRecognizer + SFSpeechAudioBufferRecognitionRequest，开启 partial results，支持时要求 on-device recognition，把通话 PCM 同时送入；每段用 generation 丢弃旧结果；不可用时降级，不能阻塞通话。

## 9. 通知内文字回复

需要 UserNotifications 和通知权限。注册 UNTextInputNotificationAction/category；App 后台通话时发本地通知，新一句覆盖旧一句；用户输入后发 typed 事件给网页；回前台或结束时清除。不要和 Capacitor 争抢 notification center delegate。

## 10. Widget

需要 WidgetKit 和独立 Widget Extension target。确认主 App 嵌入 .appex、Extension Bundle ID 是子 ID、APPLICATION_EXTENSION_API_ONLY、extension point、target membership、资源和版本号。

先做无网络/无 App Group 的静态 Widget。主 App 能开但 Widget 不出现，通常是 .appex 没嵌入、子 ID 没改或侧载没重签 Extension。

## 11. Live Activity 与灵动岛

需要 ActivityKit、WidgetKit、AppIntents，Info.plist 开启 NSSupportsLiveActivities。创建需要 iOS 16.2+，交互按钮需要 iOS 17+。

可做通话时长/静音/挂断，或状态/短句/倒计时/学习计时器。pose 用 allowlist、文本截断、数值限范围、同类只留一个、前台才新建、后台只更新、token 不放 Activity state。交互用 LiveActivityIntent，共享类型同时加入 App 与 Extension。

## 12. 原生 AI 相机

需要 AVFoundation、SwiftUI、Photos、相机/照片说明和鉴权限流的服务端。

流程：全屏相机，只采视频不采麦克风；前后摄和手动快门；预览帧降采样、变化门控、频率限制；小 JPEG 发服务端；返回 CAPTURE/WAIT；CAPTURE 后确认镜头和场景未变再拍；保存并可上传聊天；关闭通知网页。

禁止上传每一帧或全分辨率预览。服务端限制请求体、鉴权、限流和超时。

## 13. 长时间后台恢复刷新

后台超过约 30 分钟才考虑刷新，两次至少间隔 30 分钟；当前 URL 必须是 https 且 host 精确相等；使用 reloadFromOrigin；不清 Cookie、Local Storage、IndexedDB、Service Worker、URLCache 或 Keychain；离线页和其他 origin 不刷新。

## 权限总表

| 配置 | 功能 |
| --- | --- |
| NSCameraUsageDescription | 上传、原生相机 |
| NSMicrophoneUsageDescription | 语音、通话 |
| NSPhotoLibraryUsageDescription | 选择照片 |
| NSPhotoLibraryAddUsageDescription | 保存图片 |
| NSSpeechRecognitionUsageDescription | 实时字幕 |
| NSLocationWhenInUseUsageDescription | 前台定位 |
| NSLocationAlwaysAndWhenInUseUsageDescription | 到访、围栏 |
| NSSupportsLiveActivities | Live Activity |
| UIBackgroundModes: audio | 后台通话 |

只添加真正实现的权限。

## 推荐顺序

基础套壳 → 离线页 → 登录续存 → 图片/下载 → 大视频 → 相机 → 定位 → 原生通话 → CallKit → 字幕/通知 → 静态 Widget → Live Activity → 灵动岛交互。

每加一项都先让 GitHub Actions 编译通过，再真机测试。
