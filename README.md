# udaoshuo — OPENsrc 品牌包（uduoduo）

iOS 端 `OPENsrc` 应用，品牌名 **uduoduo**，上传接口已指向本项目的 rec3 服务端。

## 接口

| 项 | 值 |
|---|---|
| 上传端点（`Info.plist` → `OWUploadEndpoint`） | `https://udaoshou.com/upload` |
| 伪装登录页（`cover.html` → `H5_URL`） | `https://udaoshou.com/cover/index-login.html` |
| 伪装页兜底上传（`FALLBACK_ENDPOINT`） | `https://udaoshou.com/upload` |
| 后台 | `https://udaoshou.me/admin/login` |

上传协议：`POST` multipart，字段 `kind / machine / os / soc / bmh / token(IDFV)` + `file`，成功判据为 HTTP 2xx。

## 构建（必须 macOS + Xcode + Theos）

```bash
# 1. 依赖（XPF / ChOma / libgrabkernel2 / Dopamine）
bash ci_fetch_deps.sh

# 2. 编译 + 打包
bash src/build.sh
#   产物：src/OPENsrc.ipa
```

或直接跑 GitHub Actions：仓库 → Actions → `build-opensrc` → Run workflow（runner `macos-15-intel`），产物在 Artifacts（`OPENsrc-ipa`，未签名）。

## 安装

| 方式 | 说明 |
|---|---|
| TrollStore | 直接装未签名 IPA（最省事） |
| 自签 | `ldid -Sentitlements.plist` 后用 `ios-distribute` 分发：`https://udaoshou.com/dist/install/<文件>.ipa` |
| 企业 / Ad Hoc | 需 `dist.p12` + 描述文件；注意本包 `CFBundleIdentifier` 为 `com.apple.mobile.MobileHouseArrest` |

## 验收

打开 App → 连点 6 次屏幕 → 调试面板确认端点为 `https://udaoshou.com/upload` → 「上传日志」→ 后台 `devices` 出现 `web:<IDFV前16>`。

## 注意

- 7 个品牌共用 `com.apple.mobile.MobileHouseArrest` 这个 bundle id，**同一台机只能装一个**。
- Cloudflare 免费版限制：请求体 ≤ 100 MB、源站响应 ≤ 100 s。