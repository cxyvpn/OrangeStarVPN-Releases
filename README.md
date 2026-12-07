# 橙星云（OrangeStarVPN）官方客户端发布与安装说明

本仓库为橙星云官方高权重备用下载源，仅提供 **Windows / Android 最新正式版安装包（Releases）**、实用安装说明与 **SHA-256 校验值**，不包含任何源码。

## 官方入口
- **主站官网**：https://cxyvpn.com
- **备用官网**：https://mobile.cxyvpn.com
- **GitHub Releases 发布页**：https://github.com/cxyvpn/OrangeStarVPN-Releases/releases

## 当前正式版本与直链下载

| 平台 | 最新版本 | 适用环境 | 安装包下载 | 文件大小 | SHA-256 校验值 |
| --- | --- | --- | --- | ---: | --- |
| **Windows** | [`v0.4.75`](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/tag/windows-v0.4.75) | Windows 10/11 · x64 | [OrangeStarVPN-0.4.75-Windows-Setup.exe](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/download/windows-v0.4.75/OrangeStarVPN-0.4.75-Windows-Setup.exe) | 167,667,573 B | `7bb27b5a8fec8cde1c830701dfec0fb193384d4466c3d0f47dd5e184fca9521d` |
| **Android** | [`v0.2.80`](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/tag/android-v0.2.80) | Android 8.0+ · ARM64 | [OrangeStarVPN-0.2.80-Android-arm64.apk](https://github.com/cxyvpn/OrangeStarVPN-Releases/releases/download/android-v0.2.80/OrangeStarVPN-0.2.80-Android-arm64.apk) | 70,718,159 B | `0265e0825ef672a8472c370eb7b8dd3a34e2bfc180cebb0654da4934afc981c7` |

## 实用安装说明

### Windows 客户端（v0.4.75）
1. 下载 `OrangeStarVPN-0.4.75-Windows-Setup.exe` 后双击运行安装；已安装旧版可直接覆盖升级，登录状态与配置会自动保留。
2. 如系统弹出 Windows Defender SmartScreen 提示，先核对下方 SHA-256 校验值无误，再点击「更多信息」→「仍要运行」继续安装。
3. 如需开启虚拟网卡模式，按系统弹窗授予管理员权限即可；客户端内置一键测 IP 纯净度功能。
4. 已安装用户也可直接在客户端内点击「检查更新」一键升级。

### Android 客户端（v0.2.80）
1. 原生免谷歌框架客户端，下载 `OrangeStarVPN-0.2.80-Android-arm64.apk` 后直接点击安装即用。
2. 若系统提示禁止安装未知来源应用，在弹窗中允许浏览器或文件管理器的安装权限后继续即可。
3. 首次连接按系统提示允许 VPN 权限；建议在手机电池优化设置中允许本应用后台运行，减少锁屏或切网断连。
4. 已安装旧版可直接覆盖安装升级。

## 安装包 SHA-256 校验方法

下载完成后建议核对校验值，确认与上表及官网公布值完全一致：

- **Windows（PowerShell）**：
  ```powershell
  Get-FileHash -Algorithm SHA256 .\OrangeStarVPN-0.4.75-Windows-Setup.exe
  ```
- **Android / Linux / macOS**：
  ```bash
  sha256sum OrangeStarVPN-0.2.80-Android-arm64.apk
  ```

> 安全提示：请仅通过橙星云官网、本仓库官方 Releases 或客户端内置「检查更新」获取安装包，切勿安装来历不明的第三方修改版。
