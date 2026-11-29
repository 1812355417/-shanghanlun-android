# 伤寒抓药阁 Android WebView

## 产物

- Debug APK：`shanghanlun-debug.apk`
- 默认构建产物：`app/build/outputs/apk/debug/app-debug.apk`
- 包名：`com.shanghanlun.game`
- minSdk：24
- targetSdk / compileSdk：35

## 工程说明

- 使用 Kotlin 原生 `Activity + WebView`，无 AndroidX 依赖。
- H5 游戏位于 `app/src/main/assets/index.html`。
- 图片位于 `app/src/main/assets/images/`。
- CDN 版 `canvas-confetti` 已下载为 `app/src/main/assets/canvas-confetti.browser.min.js`，HTML 已改为本地相对路径。
- 原 HTML 中“黄柏”的图片路径已修正为实际存在的 `images/huangbai.png`。

## 已实现

- WebView 开启 JavaScript、DOM Storage、本地文件访问。
- 沉浸式全屏：隐藏状态栏和导航栏，支持刘海屏。
- 物理返回键：有网页历史则 `goBack()`，否则退出。
- WebView 背景色 `#F4EBD9`，与宣纸底色一致。
- 页面加载前窗口背景也是 `#F4EBD9`，避免白屏。
- `window.confirm` / `window.alert` 通过 WebChromeClient 映射为原生 Dialog。
- WebView 禁止外部 http(s) 跳转，完全离线运行。
- 竖屏锁定，避免游戏布局旋转。

## 构建

本机使用 Android Studio JBR 21 和 Gradle 8.9：

```bat
set JAVA_HOME=C:\Users\QIU\.jdks\jbr-21.0.11
set ANDROID_HOME=D:\Android\Sdk
gradle assembleDebug
```

已生成并验证：

- APK 使用 v2 签名，可安装。
- `aapt2 dump badging` 显示 launchable-activity 正常。
- APK 内包含 `assets/index.html`、本地 confetti JS 和 47 张图片。
- 无网络权限，完全离线。
- 已在 Pixel 7 / Android 17 模拟器上实际安装并启动：
  - 封面与第一关正常显示；
  - 状态栏、导航栏已隐藏；
  - H5 的“退出”按钮会弹出原生确认 Dialog；
  - 物理返回键在无网页历史时退出 App。
- APK SHA-256：`724EBE3A62EB7711C0F0E169893517819241FE21E33A1710C0992CE5192BB119`
- 应用名称已改为“伤寒抓药阁”，图标使用绘制的药童包装图。
- `huangbai.png` 已替换为新的透明底图片，并在游戏中设置 `1.5` 缩放。

> 工程已带 Gradle wrapper；若当前网络无法访问 Gradle 分发地址，可直接使用本机已安装的 Gradle 8.9 构建。
