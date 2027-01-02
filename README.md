# FuckColorOSPicker

基于现代 **LibXposed API 102** 的 ColorOS 17 照片与文件选择器重定向模块（零后台、纯 `RemotePreferences` 配置、无需 `WRITE_SECURE_SETTINGS` 权限）。

- 包名：`io.github.marukon.fuckcolorosphotopicker`（保持不变）
- 代码仓库：`https://github.com/Marukon/fuckcolorospicker`
- 发布仓库：`https://github.com/Xposed-Modules-Repo/io.github.marukon.fuckcolorosphotopicker`（保持不变）
- 作用域：见 [SCOPE](SCOPE)（`system`、`android`、`com.android.photopicker`、`com.coloros.filemanager`、`io.github.marukon.fuckcolorosphotopicker`）

## 功能与界面

采用底部三标签独立页面设计：
- **照片拦截**：配置全局默认照片选择器，并支持**按不同应用单独指定**（支持搜索、筛选已配置应用与系统应用，单独设为 `Google 相册` / `Android 原生照片选择` / `每次弹窗选择` / `保持系统默认` 或 `跟随全局默认`）。
- **文件拦截**：独立管理 ColorOS 文件管理（`com.coloros.filemanager`）重定向策略（恢复 Android 原生 `DocumentsUI`、每次弹窗选择或保持默认），并提供文件/目录/创建/文档四项快捷测试。
- **模块设置**：集中展示 LSPosed 服务连接与作用域状态（支持一键请求缺失作用域）、隐藏桌面图标开关与调试日志开关。

## 核心原理

### 1. 照片选择器重定向（支持按应用分流）
- ColorOS 17 将 `ACTION_PICK_IMAGES` 与 `ACTION_GET_CONTENT`（alias）路由至 `com.android.photopicker.MainActivity`。
- 模块在 `com.android.photopicker.MainActivity.onCreate(Bundle)` 中识别原始调用方包名（按 `callingPackage` / `callingActivity` / `launchedFromPackage` / `referrer` 过滤跳板包），按该应用的专属规则或全局默认策略通过 `Intent.FLAG_ACTIVITY_FORWARD_RESULT` 转发至：
  - **Google 相册**：`com.google.android.apps.photos/.picker.external.ExternalPickerActivity`
  - **Android 原生照片选择**：`com.android.providers.media.module/com.android.providers.media.photopicker.PhotoPickerActivity`（`GET_CONTENT` 为 `PhotoPickerGetContentActivity`）
  - **每次弹窗选择**：`Intent.ACTION_CHOOSER`（带防循环标记）
  - **保持系统默认**：不重定向

### 2. 文件选择器重定向（移除 `com.coloros.filemanager` 劫持）
- **系统层（零闪烁原生恢复）**：Hook `system_server` 中的 `com.android.server.pm.OplusDefaultAppPolicyManager.interceptPickerIntent`，在设为「Android 原生文件选择」时阻止其将 `com.android.documentsui` 替换为 `com.coloros.filemanager/com.oplus.filemanager.picker.PickerActivity`。
- **应用层（免重启即时生效）**：Hook `com.coloros.filemanager` 中的 `com.oplus.filemanager.picker.PickerActivity.onCreate(Bundle)`（附 `Activity.onCreate` 兜底），将 `ACTION_OPEN_DOCUMENT` / `ACTION_OPEN_DOCUMENT_TREE` / `ACTION_CREATE_DOCUMENT` / `ACTION_GET_CONTENT` 转发至 `com.android.documentsui/.picker.PickActivity` 或「每次弹窗选择」。

### 3. 配置同步
- 跨进程配置完全通过 **LibXposed API 102 原生 `RemotePreferences`**（组名 `config`）实时读写，零后台常驻、无需任何敏感权限。

## GitHub Actions

- `CI Build & Test` (`.github/workflows/ci.yml`)：运行单元测试、编译 Debug & 签名 Release APK、校验签名并上传 Artifact。
- `Automated Release` (`.github/workflows/release.yml`)：推送 `v*` tag 或手动触发，同步 `README.md`、`SCOPE`、`SUMMARY` 并发布签名 Release APK 到 GitHub Releases 与 `Xposed-Modules-Repo/io.github.marukon.fuckcolorosphotopicker`。
