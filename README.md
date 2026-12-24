# Mivara-Releases

**Mivara（幻屏）官方公开发布仓库** · Official public release repository for Mivara

本仓库仅存放可直接下载的发布产物：Windows 安装包、Linux 安装包、校验和、带 Ed25519 签名的更新清单（`latest.json` / `latest.json.minisig`），以及 Gitee 附件定位表。**不包含源代码。**

This repository hosts release artifacts only: the Windows installer, Linux packages, checksums, the Ed25519-signed update manifest (`latest.json` / `latest.json.minisig`) and the Gitee attachment locator map. **It contains no source code.**

## 下载 · Downloads

- 官网与说明：[mivara.link](https://mivara.link/)
- GitHub 最新版本：[Releases](https://github.com/wzy-777/Mivara-Releases/releases/latest)
- Gitee 国内镜像：[Zhiyuan_WZY/Mivara-Releases](https://gitee.com/Zhiyuan_WZY/Mivara-Releases/releases)
- Windows 固定名安装包：`Mivara-Setup.exe`
- Linux：`Mivara-linux-x86_64.tar.gz` / `Mivara-linux-aarch64.tar.gz`（通用包）与
  `Mivara-linux-amd64.deb` / `Mivara-linux-arm64.deb`（Ubuntu 22.04）

## 校验 · Verification

- Windows 校验和见每次发布的 `SHA256SUMS.txt`，Linux 见 `SHA256SUMS-linux.txt`。
- 应用内更新使用签名的 `latest.json` + `latest.json.minisig`；客户端内置公钥验签，并只接受清单声明的 SHA-256 与文件大小。
- Gitee 发行版附件与 GitHub 发布仓库是同一批构建产物；`gitee-assets-<tag>.txt` 只是附件地址定位表，不参与签名，下载后的字节仍按签名清单校验。

## 第三方组件 · Third-party notices

第三方组件与许可证清单随安装包分发，也保存在 GitHub 发布仓库的
[THIRD-PARTY-NOTICES.md](https://github.com/wzy-777/Mivara-Releases/blob/main/THIRD-PARTY-NOTICES.md)。
