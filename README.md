<div align="center">

<img src="docs/assets/icon.png" width="128" height="128" alt="抖音TV">

# 抖音TV · Quest 3 特别优化版

**面向 Meta Quest 3 的第三方抖音 2D 窗口客户端，适配窗口缩放与 Touch Plus 手柄。**

本项目基于抖音TV 1.0.8 开发，并遵循上游的 GPL-3.0 开源协议。 [上游项目 Amor5207/douyin-tv](https://github.com/Amor5207/douyin-tv)

[![Quest 3](https://img.shields.io/badge/Quest%203-1.0.12-2ea44f?style=flat-square)](https://github.com/clxiny/douyin-tv-quest3/actions/workflows/quest-apk.yml)
[![Android](https://img.shields.io/badge/Android-6.0%2B-3ddc84?style=flat-square&logo=android&logoColor=white)](#系统要求与安装)
[![Arch](https://img.shields.io/badge/arch-ARMv7%20%7C%20ARM64%20%7C%20x86%20%7C%20x86__64-16a34a?style=flat-square)](https://github.com/Amor5207/douyin-tv/releases/latest)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue?style=flat-square)](LICENSE)

[Quest 3 构建](https://github.com/clxiny/douyin-tv-quest3/actions/workflows/quest-apk.yml) · [上游版本](https://github.com/Amor5207/douyin-tv/releases/latest) · [界面预览](#界面预览) · [构建项目](#构建项目)

<br>

<img src="docs/screenshots/tv-feed.jpg" width="880" alt="抖音TV 推荐播放">

</div>

## Quest 3 特别优化 · 1.0.12

播放时缩放 Quest 窗口，视频和直播画面随窗口重新布局。看推荐或视频列表时，把手柄射线指向应用窗口即可用摇杆操作，无需先扣扳机。

| 摇杆方向 | 操作 |
| --- | --- |
| 上 | 上一个视频 |
| 下 | 下一个视频 |
| 左 | 呼出播放控件，或从右侧栏返回播放控件 |
| 右 | 呼出或进入右侧操作栏 |

- **关注博主** — 从「我的 → 关注博主」打开已关注的账号，按昵称或抖音号筛选已加载的列表，选中博主后浏览作品。作者正在直播时，主页会显示「看直播」。
- **关注直播** — 从「直播 → 关注直播」选择正在开播的博主。点「指定直播间」可输入房间号或 `live.douyin.com` 网页链接。

在 [GitHub Actions](https://github.com/clxiny/douyin-tv-quest3/actions/workflows/quest-apk.yml) 下载 `DouyinTV-Quest3-APK`。Quest 3 版的包名为 `ink.pengfei.douyin`，内部版本号为 `1012`。

Quest 3 版使用独立签名。首次从上游版本迁移时，需要卸载原版再安装并重新扫码登录。此后的 Quest 3 构建使用同一签名，可以覆盖更新。

GitHub Actions 使用仓库的 `DOUYIN_KEYSTORE_B64`（Base64 编码的 PKCS#12 签名库）和 `DOUYIN_STORE_PASSWORD` Secrets，校验 Quest 3 版签名证书后上传 APK。

## 上游项目简介

**抖音TV 1.0.8** 是面向智能电视、投影仪与 Android TV 盒子的抖音第三方原生客户端：

- **纯原生大屏设计**：基于 1920×1080 大屏与遥控器方向键交互打造，无多余广告与复杂层级，打开即看推荐流与直播。
- **全架构通用单包**：纯 Java 实现，不含平台原生 `.so` 库，单个安装包通用 **ARMv7（32 位）/ ARM64（64 位）/ x86 / x86_64** 架构，最低兼容 **Android 6.0（API 23）**。
- **推荐流去重**：按账号持久化记住已看视频（最近 1000 条），重启或刷久了也不再重复推送；观看历史按条带签名上报，登录后会把手机端看过的视频并入去重池。
- **高清流畅播放**：内置 Media3 ExoPlayer 硬件解码，支持 1080P / HEVC / 4K 高码率直链播放；起播前并行探测播放线路并记住最快的线路，后续优先直开，线路变慢时重新探测。
- **稳定的直播加载**：直播流首次失败会原地重试再换源，弱网下不再频繁跳过直播间。

---

## 界面预览

<table>
  <tr>
    <td width="50%"><img src="docs/screenshots/tv-feed.jpg" alt="电视端推荐播放"></td>
    <td width="50%"><img src="docs/screenshots/tv-live.jpg" alt="电视端直播播放"></td>
  </tr>
  <tr>
    <td align="center"><sub>推荐流大屏播放与磨砂浮层控制</sub></td>
    <td align="center"><sub>直播流播放与实时弹幕</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/screenshots/tv-me.jpg" alt="我的主页与设置"></td>
    <td width="50%"><img src="docs/screenshots/tv-share.jpg" alt="扫码分享视频"></td>
  </tr>
  <tr>
    <td align="center"><sub>个人主页（作品 / 喜欢 / 收藏 / 最近观看 / 设置）</sub></td>
    <td align="center"><sub>本地生成二维码一键扫码分享</sub></td>
  </tr>
</table>

---

## 功能特性

- **遥控器原生大屏交互**：顶部「直播 / 推荐 / 搜索 / 我的」胶囊导航栏默认聚焦居中「推荐」，无操作自动隐藏进入全屏播放；播放中按返回键直达顶部导航，左右键呼出控制层，上下键切视频/切直播间。
- **大屏搜索**：新增搜索标签页，支持遥控器输入、历史搜索词，以及在手机浏览器扫码输入中文关键词后立即在电视上展示结果；结果支持网格浏览与全屏连播。搜索请求带完整签名并做了节流与冷却，避免频繁触发抖音风控。
- **高清推荐流与无感切集**：采用 Media3 ExoPlayer 硬件解码与 1080P 高码率优先选流策略，配合边播边缓与自适应起播，上下切换更快；支持点赞/取消点赞、倍速、画面旋转、自动连播与作者主页浏览。
- **实时直播与智能兜底**：启动时后台预载直播列表，支持 FLV / HLS 协议交替兜底与首帧/断流自动超时跳过，避免死链长时间转圈；内置实时直播弹幕与清晰度/协议切换。
- **真实评论弹幕**：视频弹幕来源于作品真实评论，支持自由开关及滚动速度、字号、不透明度自定义。
- **扫码登录与安全验证**：支持抖音 App 扫码登录、二维码自动续期，并在触发短信安全验证时提供原生数字键盘内联验证码输入体验。
- **个人中心与云端同步**：登录态下同步查看「作品 / 喜欢 / 收藏 / 最近观看」，支持历史记录自动续播与手机局域网投送链接。
- **扫码分享视频**：播放页一键生成当前视频的抖音官方链接二维码，使用手机抖音或微信扫一扫即可快速转发给好友。
- **应用内自更新**：内置版本检测、SHA-256 校验与系统安装器唤起流程，后续新版本可在「我的 → 设置」中一键升级。

---

## 版本信息

| 项目 | 数值 |
| --- | --- |
| Quest 3 版 | `1.0.12` |
| 内部版本号 | `1012` |
| Android 包名 | `ink.pengfei.douyin` |

---

## 系统要求与安装

| 项目 | 要求 |
| --- | --- |
| 系统版本 | Android 6.0（API 23）及以上 |
| 优化设备 | Meta Quest 3 |
| 解码能力 | 支持 H.264 / H.265 硬件解码 |
| 架构兼容 | 纯 Java 实现，32 位 / 64 位 ARM 与 x86 全架构通用 |

1. 打开最近一次成功的构建，从 `DouyinTV-Quest3-APK` 产物中解压出 `DouyinTV-1.0.12-Quest3.apk`。 [GitHub Actions](https://github.com/clxiny/douyin-tv-quest3/actions/workflows/quest-apk.yml)
2. 通过 ADB 或侧载工具安装 APK 到 Quest 3。
3. 在头显中打开应用，使用手机抖音 App 扫码登录。

---

## 反馈与日志

1.0.5 起应用会自动记录诊断日志，遇到起播慢、卡住、闪退或登录问题时请附上日志：

```bash
sh tools/adb-debug.sh
```

Windows 使用 `tools\adb-debug.bat`。详细说明见 [docs/DEBUG.md](docs/DEBUG.md)。

---

## 构建项目

无需 Gradle，直接使用 Android SDK 工具链（JDK 17+、Android SDK Platform 35 与 Build-Tools 35.0.0）即可独立构建：

```shell
sh build.sh
```

如需自定义版本号或签名密钥，可通过环境变量覆盖：

```shell
DOUYIN_VERSION_NAME=1.0.12 DOUYIN_VERSION_CODE=1012 sh build.sh
```

首次构建时若 `libs/media3/jars` 不存在，脚本会自动运行 `tools/FetchMedia3.java` 拉取 Media3 1.5.1 依赖并预编译 DEX。

---

## 项目结构

| 目录 | 说明 |
| --- | --- |
| `src/ink/pengfei/douyin/` | 应用入口、主界面、扫码登录、作者主页、全屏播放与中转页面 |
| `src/ink/pengfei/douyin/net/` | 抖音接口请求、登录态管理、请求签名与直播弹幕客户端 |
| `src/ink/pengfei/douyin/model/` | 视频、直播间、用户与评论数据模型及清晰度选流策略 |
| `src/ink/pengfei/douyin/ui/` | Android TV 大屏原生播放页、弹幕层、个人中心与弹窗组件 |
| `src/ink/pengfei/douyin/update/` | 应用内自更新检查、下载、SHA-256 校验与安装流程 |
| `src/ink/pengfei/douyin/util/` | 本地缓存、图片与二维码生成、主题与偏好存储 |
| `tools/` | Media3 依赖自动拉取脚本（`FetchMedia3.java`） |

---

## 使用声明

本项目仅供个人学习与研究使用，与抖音及其关联公司无关，未获其任何授权或背书。项目本身不提供、不存储、不分发任何视频或直播内容，所有媒体资源与内容版权归原权利人所有。登录凭证仅保存在使用者本地设备，可随时退出或清除。

## 开源协议

本项目采用 [GNU General Public License v3.0](LICENSE) 开源协议。
