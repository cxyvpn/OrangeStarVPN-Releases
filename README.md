# 橙星云 OrangeStarVPN 官方发布中心

**橙星云 OrangeStarVPN：自研 Windows / Android 原生客户端、美西商宽优化与原生住宅家宽出口。**

本仓库为橙星云官方公开备用下载与校验源，仅存放双端正式版安装包（Releases）、实用安装指引与 SHA-256 校验值，不包含任何源码。

---

## 最新正式版下载直链

| 平台 | 最新版本 | 适用系统 | 安装包直链 | 文件大小 | SHA-256 校验值 |
| --- | --- | --- | --- | ---: | --- |
| **Windows** | [`v0.4.75`](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/tag/windows-v0.4.75) | Windows 10 / 11 (x64) | [OrangeStarVPN-0.4.75-Windows-Setup.exe](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/download/windows-v0.4.75/OrangeStarVPN-0.4.75-Windows-Setup.exe)（[`.sha256`](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/download/windows-v0.4.75/OrangeStarVPN-0.4.75-Windows-Setup.exe.sha256)） | 167,667,573 B | `7bb27b5a8fec8cde1c830701dfec0fb193384d4466c3d0f47dd5e184fca9521d` |
| **Android** | [`v0.2.80`](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/tag/android-v0.2.80) | Android 8.0+ (ARM64) | [OrangeStarVPN-0.2.80-Android-arm64.apk](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/download/android-v0.2.80/OrangeStarVPN-0.2.80-Android-arm64.apk)（[`.sha256`](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/download/android-v0.2.80/OrangeStarVPN-0.2.80-Android-arm64.apk.sha256)） | 70,718,159 B | `0265e0825ef672a8472c370eb7b8dd3a34e2bfc180cebb0654da4934afc981c7` |

- **Windows v0.4.75**：优化节点批量测速体验，大幅减少误报超时，连接与测速更稳；支持虚拟网卡与一键测 IP 纯净度。
- **Android v0.2.80**：原生免谷歌框架客户端，安装即用，优化后台防断连与节点测速体验。

---

## SHA-256 校验方法

下载完成后，建议先核对文件校验值，确认结果与上表及官网（https://cxyvpn.com ）完全一致后再安装：

- **Windows（PowerShell）**：
  ```powershell
  Get-FileHash -Algorithm SHA256 .\OrangeStarVPN-0.4.75-Windows-Setup.exe
  ```
- **Android / Linux / macOS**：
  ```bash
  sha256sum OrangeStarVPN-0.2.80-Android-arm64.apk
  ```

---

## 常见问题（FAQ）

### 1. 国产安卓手机没有谷歌框架，能直接安装吗？
可以。橙星云 Android 客户端为**原生免谷歌框架版本**，不依赖 Google Play 服务，下载 `OrangeStarVPN-0.2.80-Android-arm64.apk` 后直接点击即可安装使用：
- 若系统提示「禁止安装未知来源应用」，在弹窗中允许当前浏览器或文件管理器的安装权限即可继续；
- 如遇系统安全检测提示，先核对上表 SHA-256 一致后选择「继续安装」；
- 首次连接按提示授予 VPN 权限，并建议在系统电池设置中将应用设为「无限制 / 允许后台运行」，减少锁屏或切换网络后的后台断连。

### 2. Windows 首次安装弹出安全提示（SmartScreen）如何放行？
新版本安装包在 Windows Defender SmartScreen 尚未积累足够下载信誉时，可能会弹出「Windows 已保护你的电脑」提示：
1. 先用上方的 PowerShell 命令核对安装包 SHA-256 与本页及官网一致，确认文件未被篡改；
2. 在弹窗中点击 **「更多信息」** → **「仍要运行」** 即可正常安装；
3. 已安装旧版的用户可直接覆盖升级，或直接在客户端内点击「检查更新」一键完成升级；如需开启虚拟网卡模式，按系统提示允许管理员权限即可。

### 3. 使用 AI 工具时，如何选用原生家宽与一键测 IP 纯净度？
访问 ChatGPT、Claude、Gemini 等对出口 IP 质量较敏感的 AI 与流媒体服务时，建议按以下两步操作：
1. **切换原生住宅家宽线路**：打开客户端节点列表，选择标注「原生家宽 / 住宅家宽」的出口线路连接，日常浏览与常规访问则优先选用「美西商宽优化」等低延迟线路；
2. **一键测 IP 纯净度**：连接成功后，在客户端内直接使用「一键测 IP 纯净度」功能，即可直观查看当前出口地区、IP 类型与纯净度状态，确认正常后再打开 AI 工具。

---

## 官方渠道汇总

- **主站官网**：https://cxyvpn.com
- **备用官网**：https://mobile.cxyvpn.com
- **GitHub Releases 发布页**：https://github.com/cxyvpn/OrangeStarVPN-Releases/releases
- **Telegram 官方频道**：https://t.me/cxaiulove
- **官方 X（Twitter）**：https://x.com/cxyvpn

> 安全提示：请仅通过以上官方渠道或客户端内置「检查更新」获取安装包，切勿安装来历不明的第三方修改版。
