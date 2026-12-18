# Installation / 安装

[English home](../README.md) · [中文首页](../README_zh-CN.md) · [Quick start / 快速上手](quickstart.md)

## Windows x64

### Community / 社区版 1.5.2

[Download / 下载](https://github.com/yanbo-mol/YB_Mol_agent/releases/download/community-v1.5.2-windows/YB_Mol-1.5.2-win-64-UNSIGNED-8c7255a9ee33.exe) · [Release notes / 发布说明](https://github.com/yanbo-mol/YB_Mol_agent/releases/tag/community-v1.5.2-windows) · 912,772,555 bytes

SHA-256 `15a754ced9b7c8b0e929c87d909cc4aaedd8d8ea8591593444b169075bab9dc3`

```powershell
Get-FileHash -Algorithm SHA256 '.\YB_Mol-1.5.2-win-64-UNSIGNED-8c7255a9ee33.exe'
```

### Professional / 专业版 1.0.4

Eligible accounts can claim one 30-day trial. Registration alone does not start it. Existing trials retain their expiry dates. Older clients may still display three months.

符合条件的账号可领取一次 30 天试用，注册时不会自动开始。已领取的试用保留原到期时间。旧客户端可能仍显示 3 个月，请先升级。

[Download / 下载](https://github.com/yanbo-mol/YB_Mol_agent/releases/download/professional-v1.0.4-windows/YB_Mol-1.0.4-win-64-UNSIGNED-0f4bc5e82109.exe) · [Release notes / 发布说明](https://github.com/yanbo-mol/YB_Mol_agent/releases/tag/professional-v1.0.4-windows) · 913,506,132 bytes

SHA-256 `7cdb2cbee7bae61ab8aed059ad4c7fc0e40fe93e4edb085740571154e2cd6808`

```powershell
Get-FileHash -Algorithm SHA256 '.\YB_Mol-1.0.4-win-64-UNSIGNED-0f4bc5e82109.exe'
```

Run the matching command in your download folder. If the hash differs, do not run the installer.

在下载目录运行对应版本的 PowerShell 命令。若摘要不一致，请勿运行安装包。

## Install and activate / 安装与激活

1. Download the `.exe`; run the installer and choose an installation directory. The GitHub `Source code` ZIP/TAR files are not installers. / 下载并运行 `.exe` 安装程序，按向导完成安装；不要下载源码压缩包作为安装程序。
2. Launch YB_MOL Studio. This installer is unsigned; Windows may show an unknown-publisher warning. Check the source and checksum before deciding to proceed. / 启动 YB_MOL Studio。安装包尚未签名，Windows 可能提示未知发布者；请先确认来源和摘要。
3. If activation is requested, generate the request information in the activation window and send it privately to the product team. Import the returned license file or paste the license, then activate. / 如提示激活，在激活窗口生成请求信息，私下联系产品团队，取得许可证后导入文件或粘贴并激活。
4. Open a new test project in a writable folder and follow the [quick start](quickstart.md). / 在可写文件夹创建测试项目，按[快速上手](quickstart.md)操作。

Activation and usage terms: [zhaoyanbo@ccbiomol.com](mailto:zhaoyanbo@ccbiomol.com), [zhangshuai@ccbiomol.com](mailto:zhangshuai@ccbiomol.com). Download availability does not imply unrestricted licensing. External model APIs and computing services can have separate charges.

授权范围、有效期和使用条件请联系产品团队确认。可下载安装包不代表无限制授权，外部模型 API 和计算资源可能单独收费。

## Updating / 更新

Back up important projects and exported structures before updating. Use the release notes for the selected build; keep the original installer filename when checking hashes. Older filenames and screenshots may retain historical branding.

更新前备份重要项目和导出结构，以选定版本的发布说明为准。核对摘要时保留安装包原文件名；历史文件名和截图可能保留旧品牌写法。
