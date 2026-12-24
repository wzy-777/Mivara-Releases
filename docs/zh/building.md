# 安装与系统要求

> [文档索引](../README.md) · [返回 README](../../README.md) · [English](../en/building.md)

本页说明 Mivara 的系统要求、Windows 与 Linux 官方安装包的安装步骤，以及安装包校验与更新方式。Mivara 为闭源软件，不提供公开源代码或源码构建。扩展模式所需的虚拟显示器驱动安装见[虚拟显示器驱动](virtual-display.md)。

## 环境要求

| 平台 | 版本 | 说明 |
|------|------|------|
| Windows | Windows 10 1903+ / Windows 11（x64） | 安装包已含运行时 DLL 与 LGPL FFmpeg 共享库 |
| Linux | Ubuntu 22.04 / 其他 glibc 2.35+ 的 X11 桌面 | `.deb` 面向 Ubuntu 22.04；其他发行版使用通用 `.tar.gz` |

- `sender` 与 `app` 内嵌 `requireAdministrator` 清单，启动时需确认一次 UAC；`receiver` 不需要管理员权限。
- 扩展模式依赖 Windows 虚拟显示器驱动（MttVDD），安装器默认提供；详见[虚拟显示器驱动](virtual-display.md)。
- 官方不提供 macOS 发行版，也不提供源码构建。

## Windows 安装

1. 从[发布仓库](https://github.com/wzy-777/Mivara-Releases/releases/latest/download/Mivara-Setup.exe)、[Gitee 镜像](https://gitee.com/Zhiyuan_WZY/Mivara-Releases/releases) 或[官网](https://mivara.link/#download)下载 `Mivara-Setup.exe`（也可以选择具体版本的安装包）。
2. 双击安装。安装包未做代码签名，SmartScreen 可能出现「Windows 已保护你的电脑」或「发布者：未知」提示；请先核对 SHA-256，再选择「更多信息 → 仍要运行」。
3. 安装完成后启动 Mivara。接收端新装默认已开启自动接收；发送端在「连接设备」中选择设备后即可投屏、扩展或拼接。

### 安装包校验

安装包同一次发布的 `SHA256SUMS.txt` 记录了每个文件的 SHA-256。可在 PowerShell 中核对：

```powershell
Get-FileHash "$HOME\Downloads\Mivara-Setup.exe" -Algorithm SHA256
```

输出值应与 `SHA256SUMS.txt` 中 `Mivara-Setup.exe` 一行的哈希一致（不区分大小写）。不匹配时不要运行安装包，请重新下载。

## Linux 预编译包

| 文件 | 适用平台 | 说明 |
|------|----------|------|
| `Mivara-linux-x86_64.tar.gz` | x86_64、glibc 2.35+ 的 X11 桌面 | 通用便携包，内置 LGPL FFmpeg、SDL2、libcurl 等运行时库 |
| `Mivara-linux-aarch64.tar.gz` | ARM64（aarch64）、glibc 2.35+ 的 X11 桌面 | 通用便携包，内置运行时库 |
| `Mivara-linux-amd64.deb` | x86_64 Ubuntu 22.04 | Debian 包，内置运行时库 |
| `Mivara-linux-arm64.deb` | ARM64 Ubuntu 22.04 | Debian 包，内置运行时库 |

Debian / Ubuntu：

```bash
sudo apt install ./Mivara-linux-amd64.deb
# ARM64:
sudo apt install ./Mivara-linux-arm64.deb
```

其他发行版使用通用包：

```bash
tar -xzf Mivara-linux-x86_64.tar.gz
cd Mivara-linux-x86_64
./install.sh          # 默认安装到 ~/.local
sudo ./install.sh     # 或安装到 /usr/local
```

- 通用包需要系统提供 glibc 2.35+ 与 X11 桌面环境；`.deb` 仅面向 Ubuntu 22.04 ABI。
- 剪切板同步还需要 `xclip`（X11）或 `wl-clipboard`（Wayland）：`.deb` 会自动安装 `xclip | wl-clipboard`，通用包用户请自行安装。
- 扩展模式需要 Windows 发送端；Linux 可作为接收端、发送端（投屏/文件传输）以及拼接两端。

## 更新与校验

- 应用内「设置 → 软件更新」会读取带 Ed25519 签名的 `latest.json`，依次尝试 GitHub 发布仓库、Gitee 镜像与官网镜像，并用内置公钥验签；下载后的安装包还会校验 SHA-256 与文件大小。
- 如果 GitHub 不可达，会回退到 Gitee 发行版附件或 `mivara.link/downloads/` 镜像。
- 手动下载时请以发布仓库中的校验和与签名清单为准；所有固定名资产和 `latest.json` 都由同一次发布生成。
- 安全使用与连接授权说明见 [SECURITY.md](../../SECURITY.md)；第三方组件与许可证见 [THIRD-PARTY-NOTICES.md](../../THIRD-PARTY-NOTICES.md)。
