# Windows 常见问题与踩坑

## PowerShell 找不到 git、node 或 npm

关闭所有 PowerShell，重新打开后运行：

```powershell
git --version
node --version
npm --version
```

仍找不到时重装并确认加入 PATH。

## npx cap add ios 失败

检查 Node、npm、Capacitor 版本。core、CLI、iOS 主版本必须一致，不要混用 7 和 8。

## App 白屏

检查 iPhone Safari 能否打开网站、HTTPS 证书、server.url、跳转域名、手机网络，以及 Actions 是否编译了最新提交。

## 断网页不出现

确认 server.errorPath、www/index.html、执行 cap sync 的先后顺序。断网后完全关闭再冷启动测试。

## 外链或上传失效

不要覆盖 Capacitor 的 WKNavigationDelegate/WKUIDelegate。再检查 Info.plist 权限、iPhone Settings、file input 和服务端大小限制。

## Actions 没有 Run workflow

确认文件在 `.github/workflows/`、已推默认分支、YAML 有 workflow_dispatch、仓库允许 Actions，且没有 Tab/缩进错误。

## Actions 找不到 runner 或 Xcode

GitHub runner 镜像会更新。查看 runner image 公告和 Capacitor 当前要求，更新 runs-on。

## xcodebuild 找不到 scheme

检查 iOS 工程是否提交、scheme 是否 shared、workflow 用 project 还是 workspace、target 是否改名。

## Swift 文件写了但没功能

文件必须加入 App target Compile Sources。只放进目录不等于编译。Windows 改 project.pbxproj 很容易损坏，必须用 Actions 编译验证。

## Artifact 没有 IPA

检查打包生成路径和 Upload Artifact path。下载的是 ZIP，解压后才是 IPA。

## IPA 双击打不开

IPA 不是 Windows 程序，未签名 IPA 不能直接装。必须由 Sideloadly 用自己的 Apple ID 重签。

## Sideloadly 看不到 iPhone

换数据线/USB 口，解锁并信任电脑，确认 iTunes 或 Apple Devices 能看到手机，重装 Apple 驱动，重启电脑和手机。

## Apple ID 登录失败

核对账号和双重验证，只用官网下载版，不用共享证书，检查 Apple 系统状态。不要把密码发给别人。

## Bundle ID 冲突

把示例 ID 改成自己的唯一 ID。主 App 和所有 Extension 都要改。

## 主 App 能装但 Widget 不见

检查 .appex 嵌入、子 Bundle ID、最低 iOS、target membership，以及侧载是否重签 Extension。

## 无法验证完整性

可能是签名过期、手机没联网、开发者未信任、免费 App 数达到限制或描述文件冲突。重新签名并检查“设置 > 通用 > VPN 与设备管理”。

## 七天后打不开

免费 profile 到期，重新用 Sideloadly 安装或刷新。重要数据不要只留在临时签名 App 本地。

## 没有 VPN 与设备管理

通常成功安装开发签名 App 后才出现。若安装未完成，先解决 Sideloadly 错误。

## 开发者模式

前往“设置 > 隐私与安全性 > 开发者模式”，开启并重启。

## 相机一开通话没声音

相机关闭自动音频配置且不添加麦克风；通话层监听 route/config change，并有限次重建 voiceChat engine。

## 锁屏后通话停

网页 getUserMedia 不是可靠后台通话方案，需要 AVAudioEngine、background audio 和真机测试。

## CallKit 有界面没声音

必须等 provider didActivate 后启动引擎。

## 定位不实时

CLVisit、重大位置变化和围栏是省电机制，不是秒级 GPS。围栏约 100 米起步更现实，Always 权限也可能分阶段授予。

## 实时字幕没结果

检查权限、语言、设备支持和语言包。字幕必须可降级。

## 大视频拖动卡死

不要整部读入内存或依赖超大 blob URL，使用 Document Picker、security-scoped file 和 Range scheme handler。

## 灵动岛不显示或按钮不能点

检查设备、iOS 版本、Live Activities 开关、活动创建、Widget Extension 嵌入和重签。按钮需要 iOS 17 + LiveActivityIntent。

## 改名字后编译失败

显示名、target 名、product 名、Bundle ID、Swift 类型名不同。先只改 appName、CFBundleDisplayName、主 Bundle ID、Extension 子 ID。

## 公开仓库泄露信息

推送前运行：

```powershell
git status --short
git diff --cached
git log --all --stat
```

若密钥曾提交：立即撤销、生成新密钥、更新部署，再清理历史。只删除当前文件不能让旧密钥失效。
