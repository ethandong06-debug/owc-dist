# OWC App 发布仓库

OWC 控制台的公开**发行通道**。源码仓库保持私有；这里只放已经签名、可直接校验的 App 升级产物。

- 源码仓库：https://github.com/ethandong06-debug/owc-console
- 源码快照：https://github.com/ethandong06-debug/owc-console/tree/v4.1.3-h4.1.4

## App 从哪里取更新

固定主源（始终指向最新正式 Release）：

```
https://github.com/ethandong06-debug/owc-dist/releases/latest/download/app-manifest.json
```

兜底清单（main 分支）：

```
https://raw.githubusercontent.com/ethandong06-debug/owc-dist/main/app-manifest.json
```

App 先校验清单的 Ed25519 签名，再下载 APK 并校验 SHA256 与大小；最后交给 Android 系统安装器，由用户确认安装。

## 最新版本

- 版本：`A4.1.14 / 41014`
- 配套后端：`OWC V4.1.6`
- 发布页：https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.1.14
- 签名清单：https://github.com/ethandong06-debug/owc-dist/releases/latest/download/app-manifest.json
- CDN：https://aka.doubaocdn.com/s/ZKEd3W1kU2
- 飞书：https://my.feishu.cn/file/CrHlba1fcos2eaxMTomcswstnvf
- SHA-256：`f984408cce9eee6de77a1c3d25f7d9fbe7f85fe223d78891b625466553bf4487`
- 大小：32,208,071 B

## V3 全量归档

V3 App 的 `A3.*` 正式版本已全部进入 GitHub Releases，共 **103 个 tag**。本次补档的 17 个版本（A3.2.1–A3.4.3、A3.7.1、A3.7.61–A3.7.73）均有独立说明和 APK。

- 逐版本清单：https://github.com/ethandong06-debug/owc-console/blob/main/docs/releases/V3-GITHUB-ARCHIVE.md
- V3 Release 列表：https://github.com/ethandong06-debug/owc-dist/releases

## V4 全部版本

| 版本 | 日期 | 配套后端 | 摘要 | 发布页 |
|---|---|---|---|---|
| `A4.1.14 / 41014` | 2026-12-11 | `4.1.6` | 修复 V4 后台升级 `confirm must be "update"`：客户端改发 `{'confirm':'update'}`，补回归测试 | [A4.1.14](https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.1.14) |
| `A4.1.13 / 41013` | 2026-12-10 | `4.1.6` | 内置 V4.1.6；停机拆 WireGuard、卸载确认进程死亡、安装前基线与完整清理 | [A4.1.13](https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.1.13) |
| `A4.1.3 / 41003` | 2026-12-09 | `4.1.4` | 自愈备份卡与恢复、白名单 64 条预算、访客网络文案、审计 4 MB 轮转 | [A4.1.3](https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.1.3) |
| `A4.1.2 / 41002` | 2026-12-09 | `4.1.3` | 白名单开关/设备名单、漂移重放、清空策略计数 | [A4.1.2](https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.1.2) |
| `A4.1.1 / 41001` | 2026-12-09 | `4.1.2` | WireGuard 一键隧道、审计 items、LAN DHCP/WAN 速率/DDNS 状态修复 | [A4.1.1](https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.1.1) |
| `A4.1.0 / 41000` | 2026-12-09 | `4.1.1` | V4 客户端全量接入：网络、WiFi、访客、安全、自愈、策略、历史、设备 | [A4.1.0](https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.1.0) |
| `A4.0.1 / 40001` | 2026-12-08 | `H3.4.40` | 总览 Hero 与 WAN 卡间距修复、窄屏回归 | [A4.0.1](https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.0.1) |
| `A4.0.0 / 40000` | 2026-12-08 | `H3.4.40` | V4 设计令牌、页面骨架与独立路由 | [A4.0.0](https://github.com/ethandong06-debug/owc-dist/releases/tag/A4.0.0) |

旧中间版本 `A4.1.1` 已标记为【已废弃】，不要与新版本混用。升级与回滚都以 `latest` 清单或明确版本的签名清单为准。

## 每个 Release 的资产

- `OWC-V4-<版本>-arm64.apk` — 已签名的 arm64 安装包
- `app-manifest.json` — 对应版本的签名清单，`.url` 可指向直达 CDN；GitHub Release 资产作为 `mirror_urls` 镜像

Release 是版本化、不可变的下载地址；`latest` 只指向最新正式版。旧版本仍可从各自 Release 回滚下载。

## 发布新版本

1. 在私有源码仓库构建并验证 APK。
2. 用仓库外的 Ed25519 私钥生成清单。
3. 推 `release-request.json`，由 GitHub Actions 校验签名、哈希和大小后创建 Release 并上传资产。
