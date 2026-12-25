# koda-build

Koda（私有源码仓库 `xinggaoya/koda`）的公开编译发布仓库。

- 源码不在这里；GitHub Actions 使用 `KODA_SOURCE_TOKEN` 检出私有源码，在免费的公开仓库 runner 上编译多平台桌面端安装包并发布到本仓库的 Releases。
- 构建平台：Windows x64（NSIS）、macOS arm64 / x64（dmg + zip）、Linux x64（AppImage / deb / rpm）。
- 触发方式：源码仓库推送 `vX.Y.Z` tag 后自动派发 `repository_dispatch`（`event_type=release`），也支持推送本仓库 tag 或手动 `workflow_dispatch`。
- 自动更新：客户端通过 `https://gh-proxy.com/https://github.com/xinggaoya/koda-build/releases/latest/download` 读取 electron-updater 的更新元数据：
  - Windows：`latest.yml`，下载并安装 `Koda-<version>-win-x64.exe`。
  - macOS：`latest-mac.yml`（合并 arm64 / x64 两个架构的 zip），仅在配置了 Apple 签名 secrets 时发布；未签名构建不发布该文件，避免客户端更新时因签名校验失败。
  - Linux：`latest-linux.yml`，AppImage 直接替换自身文件，deb / rpm 通过系统包管理器安装。
- 构建期从 GitHub 下载的工具链（Electron、electron-builder 二进制）同样走 `gh-proxy.com`。

## 需要配置

在 `xinggaoya/koda-build`（本仓库）：

- Secret `KODA_SOURCE_TOKEN`：可只读检出私有源码仓库 `xinggaoya/koda` 的 GitHub Token。
- Variable `KODA_SOURCE_REPO`（可选，默认 `xinggaoya/koda`）。
- Secrets（可选，全部 5 个都配置后 macOS 自动签名并公证，并发布 `latest-mac.yml`；缺任何一个则按 ad-hoc 签名构建，只提供手动下载安装包）：
  - `APPLE_CERTIFICATE_P12`：base64 编码的 Developer ID Application `.p12`
  - `APPLE_CERTIFICATE_PASSWORD`：`.p12` 导出密码
  - `APPLE_NOTARIZATION_KEY_P8`：base64 编码的 App Store Connect API Key (`.p8`)
  - `APPLE_NOTARIZATION_KEY_ID`：API Key ID
  - `APPLE_NOTARIZATION_ISSUER_ID`：Issuer ID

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
3. 本仓库的 `Release` 工作流检出 `v0.1.1`，把桌面端版本号写为 `0.1.1`，在 4 个 runner 上并行构建（macOS arm64、macOS x64、Windows x64、Linux x64），汇总后发布：
   - Windows：`Koda-<version>-win-x64.exe`、`latest.yml`、`Koda-<version>-win-x64.exe.blockmap`、`Windows-Bash-Sources.tar`
   - macOS：`Koda-<version>-mac-arm64.dmg` / `.zip`、`Koda-<version>-mac-x64.dmg` / `.zip`（以及 `.dmg.blockmap` / `.zip.blockmap`）；已配置 Apple 签名时还有合并后的 `latest-mac.yml`
   - Linux：`Koda-<version>-linux-x86_64.AppImage`、`Koda-<version>-linux-amd64.deb`、`Koda-<version>-linux-x86_64.rpm`、`latest-linux.yml`
   - `SHA256SUMS.txt`

也可以在 Actions 页面手动运行 `Release`（`workflow_dispatch`），填写 `version`（如 `0.1.1`）与 `ref`（如 `v0.1.1`），或使用 `dry_run` 只做检查。
