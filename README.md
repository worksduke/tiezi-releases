# 铁子 AI 量化终端 · Windows 客户端发布仓库（Tiezi MT5 Releases）

本公开仓库**仅用于托管 铁子 AI 量化终端（Tinman / Tiezi MT5）Windows 官方单文件安装包及 SHA-256 校验文件**，不包含任何源代码。

- 官方网站：<https://tiezi.ai>
- 下载中心与版本记录：<https://tiezi.ai/updates>
- 套餐与定价：<https://tiezi.ai/plans>
- 账户与授权中心：<https://account.tiezi.ai>
- 联系支持：254372664@qq.com

---

## 下载与校验说明

1. 推荐前往官网 [下载中心](https://tiezi.ai/updates) 查看最新正式版单文件安装包（`Tiezi-MT5-Setup-<version>-x64.exe`）及校验信息。
2. 如当前网络直连 GitHub 较慢：
   - 在官网下载中心页面：展开对应版本下方的「加速中转 / GitHub 原始直链」折叠区，可直接点击加速链接下载，或复制该版本的 GitHub 原始直链。
   - 在本 GitHub 仓库的 [Releases](https://github.com/worksduke/tiezi-releases/releases) 页面：复制对应版本 Assets 下的 `.exe` 直链并拼接您信任的 HTTPS 加速前缀。
3. **完整性校验与卸载说明**：
   - 下载完成后，可在 PowerShell 中运行 `Get-FileHash .\Tiezi-MT5-Setup-<version>-x64.exe -Algorithm SHA256`，与官网页面及 `.sha256` 文件比对一致；
   - 单文件图形安装向导在安装前会自动验证内嵌载荷 SHA-256 与六大运行作用域的 ECDSA P-256 离线签名清单，任何 1 字节篡改均会被立即拒绝；
   - 安装目录内自带图形化卸载程序 `Uninstall.exe`（同步注册至 Windows「已安装的应用」），默认保留本地历史行情与账户配置，支持一键按需彻底清理。

## 安全与使用边界

- 客户端面向 Windows 10/11 x64 + MetaTrader 5（MT5），支持多合作经纪商、多黄金品种代码（如 `XAUUSD`、`GOLD_`、`XAUUSDm` 等）及模拟/实盘账户无缝切换。
- 终端与 MT5 EA 默认以**只读行情同步模式**启动；模拟与实盘策略交易均须通过指定合作经纪商账户归属核验与服务端动态签发许可校验，实盘执行还需用户在 MT5 图表参数中手动开启并受单笔手数、最大持仓与强制止损硬件熔断保护。
- 个人开发阶段暂未加购 Windows 企业代码签名证书，如出现 Windows SmartScreen 提示，请在核对官网 SHA-256 一致后再选择「仍要运行」。

---

## English Summary

This public repository hosts **official Windows single-file GUI installers (`Tiezi-MT5-Setup-<version>-x64.exe`) and `.sha256` checksums only** (no source code).

- Website: <https://tiezi.ai/en>
- Downloads & Checksums: <https://tiezi.ai/en/updates>
- Always verify the downloaded `.exe` SHA-256 against the official checksum published on `tiezi.ai`. The installer verifies its embedded payload SHA-256 and ECDSA P-256 integrity manifests across all runtime scopes before installing, and includes a graphical `Uninstall.exe`.
