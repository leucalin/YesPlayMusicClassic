# Changelog

本项目从上游 YesPlayMusic 0.4.11（`1.x` 分支末次提交 `992b23d`）继续维护，以下只记录本分支相对上游的改动。

## [0.5.0] - 2026-12-03

首个维护版本，功能与 0.4.11 保持一致，只做品牌与工程化调整，确保老用户无缝升级。

### Added

- 播放页（歌词页）新增音质显示与切换：显示当前音频的实际码率，点击可在 普通 / 较高 / 极高 / 无损 / Hi-Res 之间切换；切换后会按新音质重新加载当前歌曲并保持播放进度（未登录时仅保存偏好，登录后生效）

### Changed

- 更名为 YesPlayMusicClassic，同步更新窗口标题、托盘、菜单、Touch Bar、MPRIS、Discord Presence、媒体会话标题与各语言文案
- 发布与自动更新源改为 `leucalin/YesPlayMusicClassic`，不再跟随上游 3.x
- 版本号从 `0.4.11` 递增到 `0.5.0`
- 运行时升级：Electron 13 → 45.6、electron-builder 23 → 26、electron-updater 5 → 6
- 框架升级：Vue 2.6 → 2.7.16，Vue CLI 4.5.0 → 4.5.19；构建与 CI 改用 Node.js 22
- 适配 Electron 新 API：移除已废弃的 `enableRemoteModule`，`new-window` 事件改为 `setWindowOpenHandler`，外部链接行为不变
- 构建脚本内置 `--openssl-legacy-provider`，webpack 4 可在 Node 22 下正常构建
- 修复 3 处历史遗留的 lint 错误，`yarn lint` 现在可以跑通（仍有 7 条 warning）
- DBus/MPRIS 不可用（例如没有 `~/.dbus-keyrings` 或没有会话总线）时，主进程不再弹出致命错误对话框，改为记录日志并继续运行
- 修复 Electron 45 下窗口空白：渲染进程资源改由内置 http 服务同源加载，不再使用会被 CORS 拦截的 `app://` 协议
- 修复本地构建缺少 `VUE_APP_*` 环境变量导致接口 baseURL 为空、首页/发现页空白、歌词与在线播放失败的问题（新增 `.env.production` / `.env.development`）

### Removed

- 移除上游的 Google Analytics 统计（`G-KMJJCFZDKF`）
- 移除每小时自动同步上游的 workflow，避免 3.x 代码被自动合入

### Compatibility

以下标识保持不变，老用户可以直接覆盖安装，歌单、设置、登录状态与本地音乐库无需迁移：

- `appId`：`com.electron.yesplaymusic`
- `package.json` 的 `name`：`yesplaymusic`（决定运行时 userData 目录）
- Dexie 数据库名 `yesplaymusic`、渲染进程全局对象 `window.yesplaymusic`
