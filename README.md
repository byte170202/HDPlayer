# HDPlayer

HDPlayer 是一款面向 Windows 和 macOS 的桌面播放器，支持连接 Emby、Jellyfin 和 WebDAV 服务器。

## 下载安装

当前正式版为 **1.1.1**。[查看更新说明](https://github.com/byte170202/HDPlayer/releases/tag/v1.1.1)

| 平台 | 安装包 |
| --- | --- |
| Windows x64 | [下载 EXE 安装包](https://github.com/byte170202/HDPlayer/releases/download/v1.1.1/HDPlayer-1.1.1-win-x64.exe) |
| macOS 15.0 及以上，Apple Silicon（arm64） | [下载 DMG 安装包](https://github.com/byte170202/HDPlayer/releases/download/v1.1.1/HDPlayer-1.1.1-mac-arm64.dmg) |

其他版本见 [GitHub Releases](https://github.com/byte170202/HDPlayer/releases)。

## 主要功能

- **Emby 和 Jellyfin**：浏览电影和剧集、播放媒体并同步观看进度。
- **WebDAV**：支持列表和宫格视图，可按名称、修改时间、大小或类型排序。播放视频时自动加载同目录的同名字幕和弹幕。
- **服务器管理**：卡片显示服务类型和上次登录或连接时间，支持拖拽排序。添加或编辑服务器时可切换 HTTP 和 HTTPS、测试连接，并从本地文件、图标库或在线地址选择图标。
- **离线下载**：有 Emby 下载权限的账号可按集、按季或整剧下载。下载详情显示分集封面、简介和进度，也可以批量删除本地文件和下载任务。
- **AI 字幕翻译（实验功能）**：在「设置 → 实验功能 → AI 翻译」中配置自己的 AI 服务，为外语文字字幕显示双语字幕。

## 界面预览

### 首页

![HDPlayer 首页，展示媒体库、继续观看和最新电影](./home.png)

从「继续观看」接着上次的进度，也可以浏览媒体库和最新电影。

### 电影详情

![HDPlayer 电影详情，展示影片背景、剧情简介、音轨和字幕选项](./movie-details.png)

在详情页查看剧情简介和媒体信息，切换音轨与字幕，或继续播放和收藏影片。

*首页与电影详情使用演示数据和生成的配图。*

### 播放页面

![HDPlayer 播放页面，展示滚动弹幕、AI 双语字幕和本地播放标识](./playback.png)

滚动弹幕显示在画面上方，原文字幕和 AI 译文同时显示。进度条上的浅灰色区段标出已缓冲范围，绿色文件夹表示正在播放已下载的本地文件。

*演示画面来自 [NASA 科学可视化工作室的《Earthrise》](https://svs.gsfc.nasa.gov/4129/)，字幕、弹幕和进度均为演示数据。*

### 下载页面

![HDPlayer 下载页面，展示媒体海报、已下载集数和下载进度](./downloads.png)

在侧栏「下载」中按海报查看电影和剧集。正在下载的分集会显示进度，已下载的文件可供本地播放。

<details>
<summary>查看分集下载详情</summary>

![下载详情，展示分集进度和已下载分集的播放按钮](./download-episodes.png)

</details>

*下载截图使用演示数据和生成的海报。*

## 开始使用

打开 HDPlayer，点击「添加服务器」，选择 Emby、Jellyfin 或 WebDAV，填写服务器地址。需要登录时再填写账号和密码。点击「测试连接」确认可以访问后保存。
