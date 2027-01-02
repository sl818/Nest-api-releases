# Nest-API Releases（更新包与签名清单分发仓）

本仓是 [Nest台账（源码仓）](https://github.com/sl818/Nest-api) 的分发仓库，供 jsDelivr CDN 加速分发热更新包、全新安装包与签名清单，避免国内服务器直连 GitHub 缓慢或连接重置。

- 当前版本：**V0.51**
- Releases 下载页（双 zip 附件与版本说明）：https://github.com/sl818/Nest-api-releases/releases/tag/V0.51
- 在线热更新签名清单（jsDelivr 主源）：https://cdn.jsdelivr.net/gh/sl818/Nest-api-releases@main/update.json
- 全新安装包（含 `install/index.php`）：https://cdn.jsdelivr.net/gh/sl818/Nest-api-releases@V0.51/packages/V0.51/nest-ledger-full.zip
- 更新包（不含 `install/`，供在线热更新与已装站点升级）：https://cdn.jsdelivr.net/gh/sl818/Nest-api-releases@V0.51/packages/V0.51/nest-ledger-update.zip

## 目录说明

- `main` 分支只保存 `README.md` 与 `update.json`，**不存放任何 zip**，确保克隆轻量、jsDelivr `@main` 归档远小于 50MB。
- 每个版本的更新包与安装包放在独立不可变版本 tag（如 `V0.51`）的 `packages/<版本>/` 目录中，客户端内置 `package_url` 使用版本 tag 地址并配 Ed25519 签名与 SHA256 双重校验。
