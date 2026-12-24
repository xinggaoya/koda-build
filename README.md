# koda-build

Koda（私有源码仓库 `xinggaoya/koda`）的公开编译发布仓库。

- 源码不在这里；GitHub Actions 使用 `KODA_SOURCE_TOKEN` 检出私有源码，在免费的公开仓库 runner 上编译 Windows 桌面端安装包并发布到本仓库的 Releases。
- 触发方式：源码仓库推送 `vX.Y.Z` tag 后自动派发 `repository_dispatch`（`event_type=release`），也支持推送本仓库 tag 或手动 `workflow_dispatch`。
- 自动更新：客户端通过 `https://gh-proxy.com/https://github.com/xinggaoya/koda-build/releases/latest/download` 读取 `latest.yml` 并下载安装包。
- 构建期从 GitHub 下载的工具链（Electron、electron-builder 二进制）同样走 `gh-proxy.com`。

## 需要配置

Variables:
- `KODA_SOURCE_REPO`（可选，默认 `xinggaoya/koda`）

Secrets:
- `KODA_SOURCE_TOKEN`：可只读检出私有源码仓库的 GitHub Token

## 发布产物

- `Koda-<version>-win-x64.exe`（Windows NSIS 安装包）
- `latest.yml`、`Koda-<version>-win-x64.exe.blockmap`（electron-updater 自动更新元数据）
- `Windows-Bash-Sources.tar`（Windows Bash 运行时对应源码）
- `SHA256SUMS.txt`
