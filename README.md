# personal-assistant-data

个人助理工作台的动态数据仓库（公开只读 + 客户端 AES-256-GCM 加密）。

## 固定数据地址

- 主源（GitHub Raw）：<https://raw.githubusercontent.com/eayon-git/personal-assistant-data/main/latest.json>
- 备用源（jsDelivr）：<https://cdn.jsdelivr.net/gh/eayon-git/personal-assistant-data@main/latest.json>
- 历史归档：`archive/YYYY-MM-DD.json`

工作台首页从以上固定 HTTPS 地址读取加密 envelope，在浏览器内用 WebCrypto AES-256-GCM 解密后渲染。首页内置兜底快照仅在两个地址都不可达时使用。

## 文件结构

- `latest.json`：最新一期加密数据（envelope schema `personal-assistant-brief-envelope/1`）
- `archive/YYYY-MM-DD.json`：按日期归档的加密快照
- `README.md`：本说明

## 数据契约

- 明文 payload：`schema: "personal-assistant-brief-payload/1"`，`data` 包含 `snapshot`、`triage`、`quickCopy`、`workbenchConfig`。
- 加密 envelope：`schema: "personal-assistant-brief-envelope/1"`、`alg: "AES-256-GCM"`、`keyId: "v1"`、`compressed: "gzip" | "none"`（省略视为 `none`）、`iv`、`ciphertext`、`generatedAt`、`publishedAt`、`payloadBytes`、`payloadSha256`。明文 payload 默认 gzip 压缩后再加密，体积约减少三分之二。
- 校验定义位于本地工程 `assistant-data/schema/`。

## 更新方式

每日早报任务在云电脑生成 Markdown 与结构化 payload 后：

1. 用 `publish_latest.py --in latest.plain.json --out latest.json` 校验并加密（默认 gzip；`--no-compress` 可兼容旧客户端）；
2. 云电脑稳定工作区 `/home/user/Doubao/personal-assistant/` 执行 `scripts/publish_to_github.sh output/latest.plain.json`：通过 SSH 部署密钥提交 `latest.json` 与 `archive/YYYY-MM-DD.json`，再运行 `verify_remote.py` 校验；本机 PC 也可用 `assistant-data/scripts/publish-github.ps1` 通过 `gh api` 上传；
3. GitHub Raw 有约 5 分钟边缘缓存（jsDelivr 最长 12 小时），刚发布后若工作台仍显示旧快照，稍等几分钟后点「刷新」即可，无需重新发布工作台版本。

## 安全说明

仓库内容为 AES-256-GCM 密文，避免被搜索引擎、GitHub 搜索或路人直接阅读；但解密密钥随工作台前端包分发，因此这不是面向定向攻击者的强保密方案，请勿在 payload 中放入密码、Token 等敏感凭据。