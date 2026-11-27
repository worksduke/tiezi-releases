# 铁子 AI · Windows 客户端发布仓库（Tiezi MT5 Releases）

本公开仓库**仅用于托管 铁子 AI（Tinman / Tiezi MT5）Windows 官方单文件安装包及 SHA-256 校验文件**，不包含任何源代码。

- 官方网站：<https://tiezi.ai>
- 版本更新与下载：<https://tiezi.ai/updates>
- 账户与授权中心：<https://account.tiezi.ai>
- 联系支持：254372664@qq.com

---

## 下载与校验说明

1. 推荐前往官网 [版本更新页](https://tiezi.ai/updates) 查看所有已发布版本（支持按渠道与架构筛选及翻页）。
2. 如当前网络直连 GitHub 较慢：
   - 在官网版本更新页：展开对应版本下方的「加速中转 / GitHub 原始直链」折叠区，可直接点击默认加速链接下载，或按需更换加速中转域名 / 复制该版本的 GitHub 原始直链（**请勿直接复制官网「下载」跳转按钮地址**）。
   - 在本 GitHub 仓库的 [Releases](https://github.com/worksduke/tiezi-releases/releases) 页面：复制对应版本 Assets 下的 `.exe` 直链并拼接您信任的 HTTPS 加速前缀（如 `https://gh-proxy.com/`）。
3. **完整性校验**：
   - 下载完成后，可在 PowerShell 中运行 `Get-FileHash .\Tiezi-MT5-Setup-<version>-x64.exe -Algorithm SHA256`，与官网页面及 `.sha256` 文件比对一致；
   - 单文件安装程序在解压与安装前也会自动验证内嵌载荷 SHA-256 与全目录 ECDSA P-256 离线签名清单，任何 1 字节篡改均会被立即拒绝。

## 安全与使用边界

- 当前公测版本面向 Windows x64 + MetaTrader 5（MT5），**仅提供只读行情/账单连接、AI 分析辅助与模拟策略回测，不包含任何自动实盘下单调用**。
- 个人开发公测阶段暂未加购 Windows 企业代码签名证书，如出现 Windows SmartScreen 提示，请在核对官网 SHA-256 一致后再选择「仍要运行」。

---

## English Summary

This public repository hosts **official Windows single-file installers (`Tiezi-MT5-Setup-<version>-x64.exe`) and `.sha256` checksums only** (no source code).

- Website: <https://tiezi.ai/en>
- Releases & Checksums: <https://tiezi.ai/en/updates>
- Always verify the downloaded `.exe` SHA-256 against the official checksum published on `tiezi.ai`. The installer also verifies its embedded payload SHA-256 and ECDSA P-256 integrity manifests before modifying any files.
