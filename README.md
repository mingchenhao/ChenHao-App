# 辰皓网 · Android 客户端

用手机访问 [辰皓网](https://mingchenhaohmlt.ccwu.cc)，看文章、发动态，或开个音乐房间，让朋友和你听到同一首歌。客户端加载在线网站，并接入 Android 通知栏、锁屏媒体控制和邀请链接。

## 在辰皓网可以做什么？

- **主页与社区**：浏览最新文章，发布图文，点赞、评论，查看作者主页或发私信。
- **音乐空间**：搜索在线歌曲、导入本地音乐、查看公开歌单和同步歌词。
- **一起听**：创建房间，通过房间号或邀请链接加入，同步播放进度，听众可申请点歌。

## 选择版本

前往 [Releases](https://github.com/mingchenhao/ChenHao-App/releases) 查看已发布的安装包。两个版本使用同一个网站账号，但登录状态和本地音乐不会随内核切换自动迁移。

| 版本 | 适用情况 |
| --- | --- |
| v1.9 · WebView | 使用系统内核，安装包小，适合系统 WebView 运行正常的手机。 |
| v1.10 · GeckoView | 内置 Mozilla GeckoView 162，适合希望尝试独立内核的用户。Android 8.0 及以上，ARM64。 |

## 更新日志

### v1.10.8 · 修复华为 HarmonyOS 4.2 图片选择

### v1.10.1 · 全屏适配
- 音乐空间新增全屏入口，左侧显示专辑封面，右侧滚动显示歌词。
- 适配横屏工具栏和系统栏，退出全屏后恢复普通布局。

### v1.10
- 改用内置 GeckoView，启动时并行检查更新，连接失败最多自动重试三次。
- 保留后台音乐、系统媒体控制、文件多选和邀请链接。

### v1.9
- 增加应用更新提醒和 Android 13 及以上的通知权限申请。
- 延续后台播放、锁屏控制及邀请链接唤起。

网站功能会在线更新。在线音乐受第三方服务可用性影响，切换内核不等于网络加速。遇到问题请在 [Issues](https://github.com/mingchenhao/ChenHao-App/issues) 提供机型、系统版本、应用版本和复现步骤，请勿提交密码或登录凭证。

GeckoView：[Mozilla 源码](https://hg.mozilla.org/releases/mozilla-release/rev/b9752a64d66f3a56ba7c6ae2811da23650f41a50) · [MPL 2.0](https://www.mozilla.org/MPL/2.0/)。
