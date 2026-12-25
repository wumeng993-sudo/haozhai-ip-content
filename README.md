# 豪宅操盘IP手册 · 内容仓库

手机 APK「豪宅操盘IP手册」联网更新的内容源。APK 启动时自动检查，
总览页也可手动「检查更新」；无网或下载失败时继续使用本地内容，不白屏。
选题状态、清单勾选存在手机本地原生存储里，内容更新不会丢失。

## 文件
- `index.html`：手册全文（单文件，含样式与脚本）
- `manifest.json`：版本清单，APK 先读它判断是否有新版

## 更新流程
1. 修改 `index.html`（内容保真：不编造楼盘/价格/数据，示例标注示范）
2. `manifest.json` 里 `version` +1，`versionName` 改为新日期版本（如 2026.12.27-3），`notes` 写一句更新说明
3. 提交并推送到 GitHub 仓库 `haozhai-ip-content` 的 main 分支
4. 手机打开应用即自动更新（jsDelivr CDN 缓存可能有延迟，APK 已带时间戳参数绕过）

## 待办（首次发布）
- 把本目录推送到 GitHub 仓库 `haozhai-ip-content`（公开仓库，jsDelivr 才能分发）
- 把 `manifest.json` 里 url 的 `OWNER` 换成真实 GitHub 用户名
- APK 里 `MainActivity.UPDATE_MANIFEST_URL` 的 `OWNER` 同样替换后重新打包一次
