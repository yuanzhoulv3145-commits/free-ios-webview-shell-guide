# 免费 iOS 网页套壳教程

用 Capacitor + Swift 把一个 HTTPS 网站做成可安装到 iPhone 的 App。

这份教程专门写给 **Windows 用户**。需要下载什么、电脑和手机上分别点哪里、GitHub Actions 怎么生成 IPA、Sideloadly 怎么安装，都会一步一步写明。你不需要有 Mac；GitHub 的云端 Mac runner 会代替你编译 iOS App。

> 所有示例均已脱敏：示例域名是 `https://app.example.com`，示例包名是 `com.example.webshell`，不包含真实账号、域名、接口、密钥、IP 或坐标。

## 你最后会得到什么

- 一个打开你自己网站的 iPhone App；
- 同站页面留在 App 内，外部链接用 Safari 打开；
- 没网时显示本地错误页和“重试”按钮；
- 可选择相机、照片和文件；
- GitHub Actions 自动生成未签名 IPA；
- 不购买 Apple Developer Program 会员，也能装到自己的 iPhone 测试；
- 可继续增加 Keychain 登录、照片保存、大视频、定位、系统通话、通知回复、Widget、Live Activity、灵动岛和原生相机。

## 先读：这里的“免费”有限制

- 免费 Apple Personal Team 的安装有效期是 7 天，到期后需要重新签名安装。
- Apple 当前说明：免费账号最多注册 10 个 7 天 App ID、3 台 7 天设备，每台设备最多装 3 个此类 App。
- 公共 GitHub 仓库使用标准 GitHub-hosted runner 目前免费；私有仓库受账号套餐的 Actions 分钟额度限制。
- GitHub Actions 生成的是**未签名 IPA**，不能直接安装，最后必须用你自己的 Apple ID 签名。
- 这是个人测试和朋友自用方案，不是 App Store 上架或大规模分发方案。

官方说明：

- [Apple：免费 Personal Team 与 7 天限制](https://developer.apple.com/help/account/basics/about-your-developer-account)
- [GitHub Actions 计费说明](https://docs.github.com/en/actions/concepts/billing-and-usage)

## 第一步：准备清单

本教程只有一条路线：用 GitHub Actions 的云端 Mac runner 生成未签名 IPA，再用 Windows 上的 Sideloadly 签名安装。

你需要：

- Windows 10 或 Windows 11 电脑；
- 一台 iPhone 和可传数据的数据线；
- 一个普通 Apple Account；
- 一个 GitHub 账号；
- 你自己的 HTTPS 网站；
- Git、Node.js、Apple 设备驱动和 Sideloadly。

## 第二步：下载并安装工具

#### 1. Git

下载：[Git 官方下载页](https://git-scm.com/downloads)

Windows 安装时保持默认选项即可。安装后打开 PowerShell，输入：

```powershell
git --version
```

能看到版本号就成功了。

#### 2. Node.js 22

下载：[Node.js 官方下载页](https://nodejs.org/en/download)

选择 Node.js 22 LTS 或更高版本。安装后关闭并重新打开终端，输入：

```sh
node --version
npm --version
```

`node --version` 应显示 `v22` 或更高。

#### 3. GitHub 账号

注册：[GitHub](https://github.com/signup)

建议同时完成邮箱验证和双重验证，否则以后登录、运行 Actions 或处理安全提醒时容易卡住。

### Apple 设备驱动

Windows 必须能识别 iPhone，Sideloadly 才能安装。

1. 从 Apple 官方渠道安装 iTunes 和 iCloud for Windows；
2. 如果 Sideloadly 官方说明要求非 Microsoft Store 版本，按它的下载页面选择对应 Apple 安装包；
3. 安装后重启电脑；
4. 用数据线连接 iPhone；
5. 解锁 iPhone；
6. 手机上出现“要信任此电脑吗？”时，点“信任”并输入锁屏密码；
7. 确认 Windows 的 iTunes 或 Apple Devices 能看到这台 iPhone。

Apple 支持入口：[Apple Windows 支持](https://support.apple.com/windows)

### Sideloadly

下载：[Sideloadly 官网](https://sideloadly.io/)

本教程对应项目验证过 0.60.0。只从官方网站下载，不要使用所谓“共享证书”“永久免签”或来历不明的修改版。

## 第三步：先检查你的网站

在做 App 之前，先用 iPhone Safari 打开你的网站并检查：

- 必须是 `https://`；
- 登录能正常完成；
- 页面在手机尺寸下不会横向溢出；
- 输入框弹出键盘后还能看见正在输入的内容；
- 上传图片和文件能用；
- 音频和视频能播放；
- 退出登录有效；
- 断网后重新联网，刷新能恢复。

如果 Safari 本身就不能正常使用，套壳不会自动修好网页问题。

接下来请把示例值换成你自己的：

| 示例 | 你要换成什么 |
| --- | --- |
| `https://app.example.com` | 你的网站完整 HTTPS 地址 |
| `app.example.com` | 你的网站主机名，不带 `https://` |
| `Example Shell` | 你想显示在 iPhone 桌面的 App 名 |
| `com.example.webshell` | 你自己的唯一 Bundle ID |

Bundle ID 建议使用反向域名格式，只能包含英文字母、数字、点和连字符，例如：

```text
com.yourname.myapp
```

## 第四步：创建项目

在 Windows PowerShell 中执行：

```sh
mkdir my-ios-shell
cd my-ios-shell
npm init -y
npm install --save-exact @capacitor/core@8.5.1 @capacitor/ios@8.5.1 @capacitor/app@8.1.1
npm install --save-dev --save-exact @capacitor/cli@8.5.1
npx cap init "Example Shell" "com.example.webshell" --web-dir www
npx cap add ios
```

出现询问时选择 Swift Package Manager。Capacitor 8 默认使用 SPM。

完成后目录里应该有：

```text
my-ios-shell/
├─ ios/
├─ node_modules/
├─ package.json
├─ package-lock.json
└─ capacitor.config.*
```

如果 `npx cap add ios` 报错，先确认：

```sh
node --version
npm --version
npx cap --version
```

## 第五步：配置成远程网页 App

打开项目里的 `capacitor.config.ts` 或 `capacitor.config.json`。

如果是 JSON，改成：

```json
{
  "appId": "com.example.webshell",
  "appName": "Example Shell",
  "webDir": "www",
  "backgroundColor": "#F5F2F4",
  "server": {
    "iosScheme": "https",
    "url": "https://app.example.com",
    "allowNavigation": ["app.example.com"],
    "errorPath": "index.html"
  },
  "ios": {
    "contentInset": "never",
    "backgroundColor": "#F5F2F4"
  }
}
```

如果是 TypeScript，写成：

```ts
import type { CapacitorConfig } from '@capacitor/cli';

const config: CapacitorConfig = {
  appId: 'com.example.webshell',
  appName: 'Example Shell',
  webDir: 'www',
  backgroundColor: '#F5F2F4',
  server: {
    iosScheme: 'https',
    url: 'https://app.example.com',
    allowNavigation: ['app.example.com'],
    errorPath: 'index.html',
  },
  ios: {
    contentInset: 'never',
    backgroundColor: '#F5F2F4',
  },
};

export default config;
```

不要把 `allowNavigation` 写成 `*`。所有允许网页调用的原生能力都应该限制在你的确切网站 origin。

## 第六步：创建断网页

远程网页打不开时，App 需要一个打包在本地的页面。

在项目根目录创建 `www` 文件夹，并创建 `www/index.html`：

```html
<!doctype html>
<html lang="zh-CN">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
    <title>暂时无法连接</title>
    <style>
      :root { color-scheme: light dark; }
      body {
        min-height: 100vh;
        margin: 0;
        display: grid;
        place-items: center;
        font-family: -apple-system, BlinkMacSystemFont, sans-serif;
      }
      main { max-width: 28rem; padding: 2rem; text-align: center; }
      a { display: inline-block; margin-top: 1rem; padding: .7rem 1.2rem; }
    </style>
  </head>
  <body>
    <main>
      <h1>暂时无法连接</h1>
      <p>请检查网络后重试。</p>
      <a id="retry" href="https://app.example.com">重试</a>
    </main>
    <script>
      window.addEventListener('online', () => {
        window.location.href = 'https://app.example.com';
      });
    </script>
  </body>
</html>
```

把两处 `https://app.example.com` 都换成你自己的地址。

然后执行：

```sh
npx cap sync ios
```

每次修改网页资源、Capacitor 插件或配置后，都重新执行一次 `npx cap sync ios`。

## 第七步：设置 iOS 权限说明

打开：

```text
ios/App/App/Info.plist
```

在最外层 `<dict>` 中按实际功能增加：

```xml
<key>NSCameraUsageDescription</key>
<string>用于拍照并把你选择的照片发送到聊天。</string>

<key>NSMicrophoneUsageDescription</key>
<string>用于录制语音消息和进行语音通话。</string>

<key>NSPhotoLibraryUsageDescription</key>
<string>用于从照片库选择你要发送的图片。</string>

<key>NSPhotoLibraryAddUsageDescription</key>
<string>用于把你选择保存的图片写入照片库。</string>
```

暂时没做某项功能，就不要提前加入对应权限。权限文案必须描述真实用途，不能只写“为了更好的体验”。

## 第八步：设置 App 名字和图标

### 修改桌面名称

打开 `ios/App/App/Info.plist`，确认：

```xml
<key>CFBundleDisplayName</key>
<string>Example Shell</string>
```

把 `Example Shell` 换成你的 App 名。

### 修改图标

准备一张：

- 1024 × 1024 像素；
- PNG；
- 正方形；
- 不要自己切圆角；
- 不要带透明边缘。

Windows 操作：

1. 把 1024 × 1024 PNG 命名为 AppIcon-512@2x.png；
2. 替换 ios/App/App/Assets.xcassets/AppIcon.appiconset/ 中同名文件；
3. 打开同目录的 Contents.json，确认它引用 AppIcon-512@2x.png；
4. 提交后由 GitHub Actions 编译。

如果你的 Capacitor 版本生成了多个尺寸槽位，应使用图标生成工具导出完整 iOS AppIcon 集，再把整个 .appiconset 文件夹提交。不要只放一张文件却让 Contents.json 引用不存在的尺寸。

## 第九步：先把项目放到 GitHub

### 1. 创建仓库

1. 登录 GitHub；
2. 右上角点 `+`；
3. 点 **New repository**；
4. Repository name 填 `my-ios-shell`；
5. 选择 Public 或 Private；
6. 不要勾选自动生成 README、`.gitignore` 或 License；
7. 点 **Create repository**。

### 2. 上传代码

回到终端，在项目目录执行：

```sh
git init -b main
git add .
git commit -m "Initial iOS shell"
git remote add origin https://github.com/YOUR_GITHUB_NAME/my-ios-shell.git
git push -u origin main
```

把 `YOUR_GITHUB_NAME` 换成你的 GitHub 用户名。

### 3. 推送前确认没有秘密

绝对不要提交：

- Apple ID 密码；
- `.p12` 证书；
- `.mobileprovision`；
- API token；
- `.env`；
- 真实定位坐标；
- 数据库密码；
- 私钥。

可以先运行：

```sh
git status --short
git diff --cached
```

逐项确认将要上传的文件。

## 第十步：Windows 用 GitHub Actions 生成 IPA

### 1. 新建 workflow 文件

在项目中创建：

```text
.github/workflows/ios-unsigned-ipa.yml
```

写入：

```yaml
name: ios-unsigned-ipa

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: macos-26
    timeout-minutes: 30

    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Node
        uses: actions/setup-node@v4
        with:
          node-version: '22'

      - name: Install dependencies
        run: npm ci

      - name: Sync Capacitor
        run: npx cap sync ios

      - name: Build unsigned app
        run: |
          set -euxo pipefail
          xcodebuild \
            -project ios/App/App.xcodeproj \
            -scheme App \
            -configuration Release \
            -sdk iphoneos \
            -destination 'generic/platform=iOS' \
            -derivedDataPath "$GITHUB_WORKSPACE/dd" \
            CODE_SIGNING_ALLOWED=NO \
            CODE_SIGNING_REQUIRED=NO \
            CODE_SIGN_IDENTITY="" \
            DEVELOPMENT_TEAM="" \
            PROVISIONING_PROFILE_SPECIFIER="" \
            build

      - name: Package IPA
        run: |
          set -euxo pipefail
          APP="$GITHUB_WORKSPACE/dd/Build/Products/Release-iphoneos/App.app"
          test -d "$APP"
          mkdir -p Payload dist
          cp -R "$APP" Payload/App.app
          zip -qry dist/ExampleShell-unsigned.ipa Payload

      - name: Upload IPA
        uses: actions/upload-artifact@v4
        with:
          name: ExampleShell-unsigned-ipa
          path: dist/ExampleShell-unsigned.ipa
          if-no-files-found: error
          retention-days: 30
```

然后提交并推送：

```sh
git add .github/workflows/ios-unsigned-ipa.yml
git commit -m "Add unsigned IPA build"
git push
```

### 2. 在 GitHub 页面运行

1. 打开你的 GitHub 仓库；
2. 点击顶部 **Actions**；
3. 如果第一次使用 Actions，点击启用；
4. 左侧点 **ios-unsigned-ipa**；
5. 右侧点 **Run workflow**；
6. Branch 选择 `main`；
7. 再点绿色 **Run workflow**；
8. 等待任务出现并点进去；
9. 所有步骤变成绿色勾号后，滚动到页面底部；
10. 在 **Artifacts** 下点击 `ExampleShell-unsigned-ipa`；
11. 浏览器会下载一个 ZIP；
12. 在 Windows 中右键 ZIP，选择“全部解压”；
13. 解压后得到 `ExampleShell-unsigned.ipa`。

如果 Actions 中没有 **Run workflow**，检查：

- workflow 是否位于 `.github/workflows/`；
- 文件是否已推到默认分支；
- YAML 是否包含 `workflow_dispatch:`；
- GitHub 仓库是否允许 Actions。

## 第十一步：Windows 用 Sideloadly 安装 IPA

1. 打开 Sideloadly；
2. 用数据线连接 iPhone；
3. 解锁 iPhone并保持屏幕亮着；
4. 手机上出现“信任此电脑”时点“信任”；
5. 等 Sideloadly 的 Device 下拉框显示你的 iPhone；
6. 把 `ExampleShell-unsigned.ipa` 拖到 Sideloadly 的 IPA 区域；
7. Apple Account 一栏填写**你自己的** Apple ID；
8. 点击 **Start**；
9. 按工具提示完成 Apple 双重验证；
10. 等待日志显示 Done；
11. iPhone 打开：

    ```text
    设置 > 通用 > VPN 与设备管理
    ```

12. 点你的 Apple Account；
13. 点“信任”；
14. 回桌面打开 App；
15. 如果提示开发者模式，前往：

    ```text
    设置 > 隐私与安全性 > 开发者模式
    ```

    按提示开启并重启。

免费签名 7 天后失效。到期前重新在 Sideloadly 中安装或刷新。

## 第十二步：第一次真机验收

不要只确认“能打开”，请逐项测试：

- [ ] 有网启动时能进入网站；
- [ ] 同站链接留在 App 内；
- [ ] 外部链接用 Safari 打开；
- [ ] 完成登录后关闭 App，再打开仍符合预期；
- [ ] 断网后冷启动能看到本地错误页；
- [ ] 重新联网后点“重试”能恢复；
- [ ] 文本输入和键盘布局正常；
- [ ] 上传图片、拍照和文件选择正常；
- [ ] 麦克风权限允许和拒绝两条路径都不会卡死；
- [ ] 横竖屏符合你的设计；
- [ ] App 图标、名称和启动背景正确；
- [ ] 7 天内会安排重新签名。

## 全部原生增强功能

基础套壳跑通后，再按需增加原生模块。不要一次把所有权限都加进去。

| 功能 | iOS 框架 | 需要的权限或配置 |
| --- | --- | --- |
| Keychain 登录续存 | Security、WebKit | 精确 origin、device-only Keychain |
| 同源系统下载 | UIKit、WebKit | URL scheme/host/path 白名单 |
| 保存图片到照片 | Photos | `NSPhotoLibraryAddUsageDescription` |
| 超大本地视频 | UniformTypeIdentifiers、WebKit | Document Picker、Range、自定义 scheme |
| 原生定位和地理围栏 | CoreLocation | When In Use、Always 用途说明 |
| 后台通话音频 | AVFoundation | 麦克风、background audio |
| 系统来电/去电界面 | CallKit | CallKit 生命周期、音频激活 |
| 通话实时字幕 | Speech | `NSSpeechRecognitionUsageDescription` |
| 通知内文字回复 | UserNotifications | 通知权限、本地通知 category |
| 桌面/锁屏小组件 | WidgetKit | Widget Extension |
| Live Activity / 灵动岛 | ActivityKit、AppIntents | Live Activities、iOS 16.2/17 |
| 原生 AI 相机 | AVFoundation、SwiftUI、Photos | 相机、照片写入、服务端鉴权 |
| 长时间后台恢复刷新 | UIKit、WebKit | host gate 和时间节流 |

每项的架构、网页与原生接口、权限、系统版本和踩坑见：

**[原生功能完整说明](docs/NATIVE_FEATURES.md)**

## 最常见的问题

完整排查表见：[常见问题与踩坑](docs/TROUBLESHOOTING.md)

最常见的五个：

1. **Actions 构建成功但 IPA 装不上**：它是未签名 IPA，必须先用自己的 Apple ID 重签。
2. **App 打开白屏**：检查网站 HTTPS、证书、`server.url`、手机网络和网页控制台错误。
3. **上传或外链突然失效**：不要覆盖 Capacitor 自己的 `WKNavigationDelegate` 和 `WKUIDelegate`。
4. **小组件不存在**：Extension 没嵌入、Bundle ID 没一起改，或者侧载工具没重签 `.appex`。
5. **七天后打不开**：免费 Personal Team 描述文件到期，重新签名安装。

## 脱敏和安全检查

公开仓库前搜索：

```sh
rg -n --hidden \
  'https?://|@|password|token|secret|private.key|BEGIN .*PRIVATE KEY|([0-9]{1,3}\.){3}[0-9]{1,3}' \
  --glob '!node_modules/**' --glob '!.git/**'
```

逐条确认命中内容是公开文档或占位符，而不是真实秘密。

还要检查：

- 图片有没有聊天记录、姓名、头像或 EXIF 定位；
- README 有没有本机绝对路径；
- 示例有没有真实经纬度；
- workflow 有没有 `secrets.*`；
- Git 历史里是否曾提交过密钥；
- 第三方素材是否有使用许可。

如果密钥曾经提交过，第一件事是去服务端撤销并轮换，不是只删除文件。

## 参考资料

- [Capacitor 8 iOS 入门](https://capacitorjs.com/docs/v8/ios)
- [Capacitor 8 配置参考](https://capacitorjs.com/docs/v8/config)
- [Capacitor iOS 权限和 Capabilities](https://capacitorjs.com/docs/ios/configuration)
- [Apple Developer Account 说明](https://developer.apple.com/help/account/basics/about-your-developer-account)
- [Apple Live Activities](https://developer.apple.com/documentation/activitykit/displaying-live-data-with-live-activities)
- [GitHub Actions 计费说明](https://docs.github.com/en/actions/concepts/billing-and-usage)
- [Sideloadly 官网](https://sideloadly.io/)

## 版本说明

本文最后核对日期：2026-12-02。

工具版本、GitHub runner 和 Apple 限制会变化。实际操作前优先查看上面的官方链接。
