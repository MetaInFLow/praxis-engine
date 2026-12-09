# praxis-engine

Public release asset repository for **Praxis** Sidecars and local runtimes (OpenViking knowledge engine and future Sidecar components).

## Distribution Index

- OpenViking Knowledge Engine: [`engine.distribution.json`](./engine.distribution.json)
  - Raw URL: `https://raw.githubusercontent.com/MetaInFLow/praxis-engine/main/engine.distribution.json`

## Releases

- `engine-0.5.2`: OpenViking `0.5.2` standalone Python runtime (`darwin-arm64`, `win32-x64`)

## 版本管理

Praxis Panel 启动时按 `remoteUrl` 拉取本文件，索引里的 `channels` 决定安装哪个平台包、校验哪份 SHA-256。因此**索引先于资产**：Release 资产就位后再改索引，两者必须指向同一份字节。

### 发布一个新版本

1. 装配运行时目录：python-build-standalone 解释器 + `openviking==<version>` 的 PyPI wheels，目录内需存在通道 `pythonRelativePath` 指向的解释器。
2. 打 zip 并产出元数据（`apps/workbench/scripts/bundle-engine-dist.mjs`）：输出 `<archive>.zip` 与 `<archive>.zip.json`，含 `sha256`、`size`、`unpackedBytes`。
3. 发布并回写索引（`scripts/publish-engine-release.mjs`，在 `knowledge-unified-retrieval` 仓库根目录执行）：

   ```bash
   node scripts/publish-engine-release.mjs \
     --repo MetaInFLow/praxis-engine \
     --tag engine-<version> \
     --archive praxis-engine-<version>-<platform>-<arch>.zip \
     --metadata praxis-engine-<version>-<platform>-<arch>.zip.json \
     --license AGPL-3.0 \
     --mirror-url <镜像地址>
   ```

   脚本执行 `gh release create/upload`，并把同一份 `sha256` / `size` 回写到应用内嵌的 `engine.distribution.json`（默认 `apps/workbench/desktop/engine.distribution.json` 相对仓库根目录）；本仓库的索引需要同步同样的通道字段。

### 索引字段约定

- `url`：官方 GitHub Release 地址，永远是权威来源。
- `mirrorUrls`：加速镜像，仅允许 https，必须指向同一份字节。
- `version` / `sha256` / `archiveName`：三者共同构成安装身份。客户端只拼接**同版本、同摘要**的镜像；摘要不符直接判失败，不降级、不换源。
- 下载顺序：`PRAXIS_ENGINE_MIRROR_URL`（企业 ZIP 基地址，可选）→ 通道 `urls`（若配置）→ `mirrorUrls` → 应用内嵌索引里同版本同摘要的镜像 → 通道 `url`（官方地址，始终作为最后兜底）。所有来源共用通道 `sha256`。

### 升级检查清单

- [ ] 两个平台通道的 `version`、`archiveName`、`sha256`、`size`、`unpackedBytes` 全部同步更新。
- [ ] 发布后核对 GitHub 资产 `digest` 与索引 `sha256` 一致。
- [ ] 抽查每个 `mirrorUrls` 返回 200/206，且首段字节与官方一致。
- [ ] 记录本次装配的 Python 与 wheel 版本到通道 `source` 字段。

### 当前版本

| 通道 | 版本 | 状态 |
| --- | --- | --- |
| `win32-x64` | `0.5.2` | 已发布 |
| `darwin-arm64` | `0.5.2` | 已发布 |

上游 PyPI `openviking` 已发布到 `0.5.8`，本仓库尚未跟进；升级时按上面三步走，不要直接改 `sha256` 指向旧包。
