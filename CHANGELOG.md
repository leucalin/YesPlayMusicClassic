# Changelog

本项目从上游 YesPlayMusic 0.4.11（`1.x` 分支末次提交 `992b23d`）继续维护，以下只记录本分支相对上游的改动。

## [0.5.0] - 2026-12-03

首个维护版本，功能与 0.4.11 保持一致，只做品牌与工程化调整，确保老用户无缝升级。

### Changed

- 更名为 YesPlayMusicClassic，同步更新窗口标题、托盘、菜单、Touch Bar、MPRIS、Discord Presence、媒体会话标题与各语言文案
- 发布与自动更新源改为 `leucalin/YesPlayMusicClassic`，不再跟随上游 3.x
- 版本号从 `0.4.11` 递增到 `0.5.0`

### Removed

- 移除上游的 Google Analytics 统计（`G-KMJJCFZDKF`）
- 移除每小时自动同步上游的 workflow，避免 3.x 代码被自动合入

### Compatibility

以下标识保持不变，老用户可以直接覆盖安装，歌单、设置、登录状态与本地音乐库无需迁移：

- `appId`：`com.electron.yesplaymusic`
- `package.json` 的 `name`：`yesplaymusic`（决定运行时 userData 目录）
- Dexie 数据库名 `yesplaymusic`、渲染进程全局对象 `window.yesplaymusic`
