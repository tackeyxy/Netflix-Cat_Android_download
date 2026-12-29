# Netflix-Cat_Android_download

网飞猫净化版 Android APK 发布与在线更新仓库。

## 下载

前往 [Releases](../../releases/latest) 页面下载最新版本的 APK（`NetflixCat_<版本号>_clean.apk`）。

## 应用内更新机制

净化版 APK 的「我的 → App更新」以及自动检查更新已改为读取本仓库的 Latest Release：

- 检测更新地址：`https://api.github.com/repos/tackeyxy/Netflix-Cat_Android_download/releases/latest`
  - 优先通过前缀代理访问：`https://v4.gh-proxy.org/https://api.github.com/repos/tackeyxy/Netflix-Cat_Android_download/releases/latest`
  - 代理失败时回退直连 GitHub API
- 版本比较：Release 的 `tag_name`（如 `v3.5.1`）与已安装 APK 的 `versionName` 逐段比较
- APK 下载地址：`https://v4.gh-proxy.org/` + Release 中 `.apk` 资产的 `browser_download_url`
- 下载完成后由应用内更新框架校验并调起系统安装器（FileProvider）

## 发布新版本

1. 提升 APK 的 `versionName`（例如 `3.5.1` → `3.5.2`）并同步提升 `versionCode`（例如 `30501` → `30502`），使用同一签名证书重新签名。
2. 在 GitHub 创建新的 Release：
   - Tag 使用 `vX.Y.Z`（例如 `v3.5.2`），必须大于已安装版本的 `versionName`；
   - 上传 `.apk` 资产（建议命名 `NetflixCat_X.Y.Z_clean.apk`）；
   - 不要勾选 *Set as a pre-release* 或保存为草稿，否则 `/releases/latest` 不会返回该版本。
3. 已安装旧版本的用户点击「App更新」即可检测到新版本，确认后通过 `v4.gh-proxy.org` 代理下载并安装。

## 当前版本

| 版本 | 说明 |
| --- | --- |
| v3.5.1 | 首个内置 GitHub Release 检测更新 + 代理下载安装的净化版（原 3.5.1 净化内容） |
