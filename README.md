# pontex-codex-mirror

把 Codex 桌面版同步到 PonteX 的 R2 镜像（`https://mirror.ponte-x.com/codex-app/`），供 PonteX One 安装时作为下载源之一。

- 每 30 分钟检查一次上游（[Wangnov/codex-app-mirror](https://github.com/Wangnov/codex-app-mirror)）有没有新版本。
- 有新版本时：macOS 安装包优先从 OpenAI 官方 CDN 下载，核对 SHA-256，再用 `codesign` / `spctl` 验 OpenAI 的开发者签名；
  Windows 安装包核对 SHA-256、微软商店登记的哈希和商店签名。全部通过才上传。
- 所有文件上传并核对长度之后，最后才切换 `latest/release-manifest.json`。任何一步失败，用户都不会看到半成品。
- PonteX One 在用户电脑上安装前还会再验一次签名。

只有工作流，没有其他代码。日志在 `logs` 分支。

配置：Secrets `R2_ACCOUNT_ID`、`R2_ACCESS_KEY_ID`、`R2_SECRET_ACCESS_KEY`；Variables `R2_BUCKET`、`R2_PUBLIC_BASE`。
