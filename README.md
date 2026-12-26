# FuckColorOSPhotoPicker

基于现代 **LibXposed API 102** 的 ColorOS 17 照片选择器重定向模块（零后台、无需 `WRITE_SECURE_SETTINGS` 权限、无需重启系统）。

- 包名：`io.github.marukon.fuckcolorosphotopicker`
- 代码仓库：`https://github.com/Marukon/fuckcolorosphotopicker`
- 发布仓库：`[https://github.com/Marukon/fuckcolorosphotopicker](https://github.com/Xposed-Modules-Repo/io.github.marukon.fuckcolorosphotopicker)`
- 作用域：见 [SCOPE](SCOPE)（`com.android.photopicker`、`io.github.marukon.fuckcolorosphotopicker`）

## 核心原理

- 通过 ColorOS 17 `照片和视频_17.0.14.apk` 分析确认：`ACTION_PICK_IMAGES` 与 `ACTION_GET_CONTENT`（alias）均进入 `com.android.photopicker.MainActivity`。
- 模块直接 Hook `com.android.photopicker.MainActivity.onCreate(Bundle)`，通过 `Intent.FLAG_ACTIVITY_FORWARD_RESULT` 将选图请求转发至：
  - **Google 相册**：`com.google.android.apps.photos/.picker.external.ExternalPickerActivity`
  - **Android 原生照片选择器**：`com.android.providers.media.module/com.android.providers.media.photopicker.PhotoPickerActivity`（`GET_CONTENT` 为 `PhotoPickerGetContentActivity`）
  - **每次弹窗选择**：`Intent.ACTION_CHOOSER`
  - **仅记录日志**：排查用
- 跨进程配置完全通过 **LibXposed API 102 原生 `RemotePreferences`**（组名 `config`）读写，无需任何敏感权限或 ADB 授权。

## GitHub Actions

- `CI Build & Test` (`.github/workflows/ci.yml`)：运行单元测试、编译 Debug & 签名 Release APK、校验签名并上传 Artifact。
- `Automated Release` (`.github/workflows/release.yml`)：推送 `v*` tag 或手动触发，发布签名 Release APK 到 GitHub Releases（如配置 `LSP_REPO_TOKEN` 则同步至 `Xposed-Modules-Repo/io.github.marukon.fuckcolorosphotopicker`）。
