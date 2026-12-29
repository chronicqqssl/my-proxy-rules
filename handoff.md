# Handoff 交接文档

本文档记录 `my-proxy-rules` 公开仓库的结构、规则计数、顺序与隐私约束，以及后续可扩展方向，方便随时切换其他 AI 模型或人工继续维护。

## 1. 仓库基本信息

- **仓库地址**：`https://github.com/chronicqqssl/my-proxy-rules`
- **可见性**：`PUBLIC`（完全公开，用于永久 Raw 直链免 Token 订阅）
- **默认分支**：`main`
- **提交者身份规范**：统一使用 GitHub noreply 邮箱（`320842757+chronicqqssl@users.noreply.github.com`）
- **仓库文件（仅 4 个）**：
  - `AI.list`：客户端直接订阅的纯匹配项规则集（无策略名）
  - `rules.list`：含策略名的通用完整规则参考母本（不直接作为 `RULE-SET` 订阅）
  - `README.md`：使用说明与 Surge / Loon 订阅示例
  - `handoff.md`：本交接文档

## 2. 文件分工与当前规则计数

### `AI.list`（客户端直接订阅）
- **启用规则**：**18 条**（OpenAI 4 + Anthropic 3 + Google AI 6 + xAI 2 + 其他头部助手 3）
- **注释备选**：**17 条**（AI 编程 5 + 多模态 6 + 聚合/开源模型/翻译/角色 6）
- **格式要求**：
  - 行尾**绝对不带策略名**（不写 `,AI`）
  - 不含 `RULE-SET`、不含 `FINAL`

### `rules.list`（通用参考母本）
- **启用规则**：**30 条**
  1. AI 主流核心（`AI`）：18 条
  2. 声网与实时音视频直连（`DIRECT`）：4 条（`agora.io` / `sd-rtn.com` / `rtnsvc.com` / `rtesvc.com`）
  3. 局域网与保留地址直连（`DIRECT,no-resolve`）：4 条（`10.0.0.0/8`、`127.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）
  4. 远程规则集（`DIRECT`）：3 条（`Apple.list`、`Microsoft.list`、`cncidr.txt`）
  5. 兜底（`Proxy`）：1 条（`FINAL,Proxy`）
- **注释备选**：**17 条**（与 `AI.list` 保持同步，行尾带 `,AI`）

## 3. 顺序与隐私约束（硬性要求）

1. **顺序约束**：
   - 全部 AI 规则（及 `AI.list` 订阅项）**必须排在 `Microsoft.list` 之前**，避免 `copilot.microsoft.com` 等域名被微软规则集抢先匹配为直连。
   - `cncidr.txt` **禁止加 `no-resolve`**，确保先解析域名 IP 再按中国大陆 CIDR 准确匹配。
   - `FINAL,Proxy` 必须位于 `rules.list` 最末。
2. **隐私红线**：
   - 严禁向本公开仓库的任何文件或提交历史中写入个人域名、自建服务域名、客户端配置段头、节点信息、私有服务器 IP、Token 或订阅链接。
   - 个人直连域名只允许保存在各设备本地客户端配置中。
3. **同步维护**：
   - 增删或启用/注释 AI 规则时，需同步更新 `AI.list`、`rules.list` 以及本文档的规则计数。

## 4. 后续可扩展方向

1. **派生多端格式**：按需增加构建脚本或 GitHub Actions，从 `AI.list` 自动派生 Clash / Mihomo YAML（`payload:` 列表）或 Quantumult X（`HOST` / `HOST-SUFFIX`）格式文件。
2. **镜像加速分发**：如遇 `raw.githubusercontent.com` 访问不稳定，可按需接入 Cloudflare Pages 或 Cloudflare Workers 提供自定义域名镜像分发。
3. **细分业务直连规则集**：如需在多设备共享声网等通用直连规则，可另行拆分纯匹配项的 `Direct.list`（不含策略名，同样严禁包含个人域名）。
