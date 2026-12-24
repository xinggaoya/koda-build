# koda-build

Koda（私有源码仓库 `xinggaoya/koda`）的公开编译发布仓库。

- 源码不在这里；GitHub Actions 使用 `KODA_SOURCE_TOKEN` 检出私有源码，在免费的公开仓库 runner 上编译 Windows 桌面端安装包并发布到本仓库的 Releases。
- 触发方式：源码仓库推送 `vX.Y.Z` tag 后自动派发 `repository_dispatch`（`event_type=release`），也支持推送本仓库 tag 或手动 `workflow_dispatch`。
- 自动更新：客户端通过 `https://gh-proxy.com/https://github.com/xinggaoya/koda-build/releases/latest/download` 读取 `latest.yml` 并下载安装包。
- 构建期从 GitHub 下载的工具链（Electron、electron-builder 二进制）同样走 `gh-proxy.com`。

## 需要配置

在 `xinggaoya/koda-build`（本仓库）：

- Secret `KODA_SOURCE_TOKEN`：可只读检出私有源码仓库 `xinggaoya/koda` 的 GitHub Token。
- Variable `KODA_SOURCE_REPO`（可选，默认 `xinggaoya/koda`）。

在 `xinggaoya/koda`（私有源码仓库）：

- Secret `KODA_BUILD_TOKEN`：对 `xinggaoya/koda-build` 有 `contents: write` 权限、可派发 `repository_dispatch` 的 GitHub Token。
- Variable `KODA_BUILD_REPO`（可选，默认 `xinggaoya/koda-build`）。

配置示例（在本机已登录 `gh` 的情况下）：

```bash
gh auth token | gh secret set KODA_SOURCE_TOKEN --repo xinggaoya/koda-build

gh auth token | gh secret set KODA_BUILD_TOKEN --repo xinggaoya/koda

gh variable set KODA_SOURCE_REPO --body xinggaoya/koda --repo xinggaoya/koda-build
```

## 发布流程

1. 给源码仓库打 tag 并推送：

   ```bash
   git tag v0.1.1
   git push origin v0.1.1
   ```

2. `xinggaoya/koda` 的 `Release on tag` 工作流派发 `repository_dispatch` 到本仓库。
3. 本仓库的 `Release` 工作流检出 `v0.1.1`，把桌面端版本号写为 `0.1.1`，构建并发布：
   - `Koda-<version>-win-x64.exe`（Windows NSIS 安装包）
   - `latest.yml`、`Koda-<version>-win-x64.exe.blockmap`（electron-updater 自动更新元数据）
   - `Windows-Bash-Sources.tar`（Windows Bash 运行时对应源码）
   - `SHA256SUMS.txt`

也可以在 Actions 页面手动运行 `Release`（`workflow_dispatch`），填写 `version`（如 `0.1.1`）与 `ref`（如 `v0.1.1`），或使用 `dry_run` 只做检查。
