# 虎扑 Duo

> [!IMPORTANT]
> 正式签名 APK 可从 [GitHub Releases](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.hupuduo/releases/latest) 下载并免费试用。正式激活赞助金额为 **29.9 元**。购买前请在「激活」页点击「测试服务器连接」，确认成功后扫码添加 **江南小虫虫**，备注 **「虎扑」** 联系作者购买激活。
>
> **同一设备可免费试用一次，连续 2 小时，仅包含首页主导航适配。** 图文详情、视频、自定义顶栏和状态区属于正式授权功能。
>
> **授权使用声明：** 经确认存在破解、恶意篡改或绕过授权的行为，将回收相关激活码并撤销授权，包含已付费的授权。法律另有规定的除外。
>
> <a href="previews/support-wechat.png"><img src="previews/support-wechat.png" alt="江南小虫虫的微信赞助二维码" width="190"></a>

面向小米 18 Fold 的虎扑折叠屏适配。根据内外屏和旋转姿态布置玻璃主导航、顶栏、时间圆环、帖子操作栏和视频播放器，支持可拖动比例的视频评论区。

## 免费试用与正式激活

| 功能 | 免费试用 | 正式激活 |
| --- | --- | --- |
| 内外屏横竖屏首页主导航、玻璃滑选及原生标签切换 | 支持 | 支持 |
| 自定义顶栏、时间、电量与信号圆环、系统状态栏适配 | 保留虎扑和系统的原生样式 | 支持 |
| 图文详情及互动栏、视频播放器与评论区、搜索、个人主页等页面适配 | 保留原生布局 | 支持 |
| 授权时长 | 同一设备免费领取一次，连续 2 小时 | 永久激活 |

**领取试用**

1. 安装模块并在 LSPosed 启用虎扑作用域，先打开虎扑完成设备登记。
2. 返回虎扑 Duo的「激活」页，点击「免费试用 2 小时」，完成联网验证后即可体验。
3. 从领取成功开始连续计时。可在激活页查看剩余时间，同一设备重新领取、重装或升级 Duo 均沿用首次截止时间，到期后自动恢复原生界面。

**正式激活**

1. 在虎扑 Duo的「激活」页点击「测试服务器连接」，确认连接成功后，再联系作者购买正式激活。
2. 打开虎扑完成设备登记，返回「激活」页点击「复制授权请求」，将完整请求发送给作者。
3. 粘贴作者提供的授权包，再次测试服务器连接，成功后点击激活。

## 版本发布说明

**最新更新 · 0.1.185 · 2027-01-01（北京时间）**

- 新增虎扑 8.2.80.12212（12354）适配。
- 从热榜切到视频时，右栏平滑过渡。改善视频加载、评论输入和窄分栏内的重播操作。
- 优化专区和个人页滚动时的顶边、赛程及比赛详情布局，修复相册切屏后焦点和画幅异常。
- 外屏正竖和倒竖默认使用右侧导航。需要底栏时，可在「常规」关闭「外屏竖屏右侧栏」。
- 按住导航项即可预览，松手再切页。改善慢拖和跨多个标签点按时的停顿。
- 新增默认开启的「弱化背景对比」，并在关于页加入微信 Duo。

[下载 0.1.185 正式版 APK](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.hupuduo/releases/download/186-0.1.185/HupuDuo-0.1.185.apk) · [SHA-256 校验文件](https://github.com/Xposed-Modules-Repo/io.github.fengwenhua.hupuduo/releases/download/186-0.1.185/SHA256SUMS)

[查看完整版本更新记录](CHANGELOG.md)

## 效果预览

以下实拍保留原有布局。新版外屏竖屏默认使用右侧栏，关闭后可使用图中的底栏。

以下为正式授权功能的效果预览，使用小米 18 Fold 上运行的虎扑 Duo 0.1.104 正式版及虎扑 8.2.77.12102（12346）实拍。截图已添加对应姿态的设备外框，展示内外屏竖屏和常用横屏。点击截图可查看大图。

### 首页与玻璃导航

以 NBA 频道展示实际信息流及比分内容。竖屏使用底部玻璃导航，横屏把主导航移到右侧，顶栏避开摄像头。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/home-cover-portrait-framed.webp"><img src="previews/home-cover-portrait-framed.webp" alt="外屏竖屏首页与玻璃导航" width="270"></a> | <a href="previews/home-inner-portrait-framed.webp"><img src="previews/home-inner-portrait-framed.webp" alt="内屏竖屏首页与玻璃导航" width="270"></a> |
| 横屏 | <a href="previews/home-cover-landscape-right-framed.webp"><img src="previews/home-cover-landscape-right-framed.webp" alt="外屏横屏首页与玻璃导航" width="390"></a> | <a href="previews/home-inner-landscape-right-framed.webp"><img src="previews/home-inner-landscape-right-framed.webp" alt="内屏横屏首页与玻璃导航" width="390"></a> |

### 图文详情

保持虎扑单栏阅读，竖屏采用独立圆形顶栏按钮和悬浮互动栏，横屏将控制移到侧边。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/detail-cover-portrait-framed.webp"><img src="previews/detail-cover-portrait-framed.webp" alt="外屏竖屏图文详情" width="270"></a> | <a href="previews/detail-inner-portrait-framed.webp"><img src="previews/detail-inner-portrait-framed.webp" alt="内屏竖屏图文详情" width="270"></a> |
| 横屏 | <a href="previews/detail-cover-landscape-right-framed.webp"><img src="previews/detail-cover-landscape-right-framed.webp" alt="外屏横屏图文详情" width="390"></a> | <a href="previews/detail-inner-landscape-right-framed.webp"><img src="previews/detail-inner-landscape-right-framed.webp" alt="内屏横屏图文详情" width="390"></a> |

### 视频播放

独立播放器保留原画幅，留边使用画面虚化填充，控制栏放在右侧，进度保留在底部。

| 方向 | 外屏 | 内屏 |
| --- | --- | --- |
| 竖屏 | <a href="previews/video-cover-portrait-framed.webp"><img src="previews/video-cover-portrait-framed.webp" alt="外屏竖屏视频播放" width="270"></a> | <a href="previews/video-inner-portrait-framed.webp"><img src="previews/video-inner-portrait-framed.webp" alt="内屏竖屏视频播放" width="270"></a> |
| 横屏 | <a href="previews/video-cover-landscape-right-framed.webp"><img src="previews/video-cover-landscape-right-framed.webp" alt="外屏横屏视频播放" width="390"></a> | <a href="previews/video-inner-landscape-right-framed.webp"><img src="previews/video-inner-landscape-right-framed.webp" alt="内屏横屏视频播放" width="390"></a> |

### 视频评论区

竖屏从下方展开评论，内屏横屏侧边分栏，分隔线用于调整视频与评论区比例。

| 外屏竖屏 | 内屏横屏 |
| --- | --- |
| <a href="previews/video-comments-cover-portrait-framed.webp"><img src="previews/video-comments-cover-portrait-framed.webp" alt="外屏竖屏视频评论区" width="270"></a> | <a href="previews/video-comments-inner-landscape-right-framed.webp"><img src="previews/video-comments-inner-landscape-right-framed.webp" alt="内屏横屏视频评论区" width="400"></a> |

## 安装与使用

1. 仅适用于小米 18 Fold。已适配虎扑 8.2.80.12212（12354）、8.2.77.12102（12346）和 8.2.76.12013（12338）。
2. 按上方公告获取签名 APK，安装后在 LSPosed 管理器启用模块。
3. 勾选「虎扑」（`com.hupu.games`），打开模块并重新打开虎扑。
4. 正式激活用户建议勾选「系统界面」（`com.android.systemui`），重新加载对应系统进程后体验系统状态区适配。
5. 在模块「设置」页可查看宿主版本及适配状态，调整外观与校准项目。

模块包名为 `io.github.fengwenhua.hupuduo`。
