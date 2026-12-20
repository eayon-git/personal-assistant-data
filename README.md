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
- 加密 envelope：`schema: "personal-assistant-brief-envelope/1"`、`alg: "AES-256-GCM"`、`keyId: "v1"`、`iv`、`ciphertext`、`generatedAt`、`publishedAt`、`payloadBytes`、`payloadSha256`。
- 校验定义位于本地工程 `assistant-data/schema/`。

## 更新方式

每日早报任务在云电脑生成 Markdown 与结构化 payload 后：

1. 用 `publish_latest.py --in latest.plain.json --out latest.json` 校验并加密；
2. 以 GitHub 连接器或本机已登录的 `gh` CLI 更新 `latest.json` 与 `archive/YYYY-MM-DD.json`；
3. 工作台首页点击「刷新」或重新打开即可看到新数据，无需重新发布工作台版本。

## 安全说明

仓库内容为 AES-256-GCM 密文，避免被搜索引擎、GitHub 搜索或路人直接阅读；但解密密钥随工作台前端包分发，因此这不是面向定向攻击者的强保密方案，请勿在 payload 中放入密码、Token 等敏感凭据。