<div align="center">

# EasyTouch M3

**安卓悬浮球 / 辅助触控工具，单 APK 直装，无需 Root，最低 Android 4.0（API 14）**

`com.hyl.easytouch.m3` · `versionCode 79` · `minSdk 14` · `targetSdk 34` · MIT

[下载最新版 v3.4.45](https://aka.doubaocdn.com/s/3mtNAnzjST) · [GitHub Releases](../../releases) · [主仓库（Gitee）](https://gitee.com/cold-strange/EasyTouch-M3) · [完整更新日志](https://gitee.com/cold-strange/EasyTouch-M3/blob/master/CHANGELOG.md)

</div>

---

> **镜像说明**
>
> 本仓库是 `EasyTouch-M3` 的 GitHub 镜像。主仓库在 Gitee（`cold-strange/EasyTouch-M3`），版本号、安装包与完整日志以 Gitee 为准。
> 下载可直接走本仓库 Releases（v3.0.0 → v3.4.45 已补齐）；v3.0.0 那一版的附件里附带 v1.0.0～v2.9.0 全部历史构建的 zip。
> 包名与旧版 EasyTouch（`com.shere.assistivetouch`，竞技世界发行）不同，本项目是非官方重制，只沿用了「悬浮球 + 九宫格面板」的交互形态。

## 项目简介

常驻式悬浮球：屏幕边缘留一个可拖动的球，点开是九宫格面板，截屏、下拉通知栏、手电筒、清理后台、常用应用入口收在一处。

反编译 + patch 结构，无可追溯 git 历史，**源码不在本仓库**。仓库承担版本归档：每个构建对应一个 tag 与 Release，正文写明改动、versionCode、体积、SHA-1 与下载入口。

- 当前版本：**3.4.45**（versionCode 79，1,486,036 B）
- 归档区间：1.0.0 → 3.4.45，共 65 个构建
- 分发包：单 APK，无动态特性、无第三方 SDK、无广告与统计埋点

## 近期版本

| 版本 | versionCode | 包体 | SHA-1 前 8 位 | 要点 |
| --- | --- | --- | --- | --- |
| 3.4.45 | 79 | 1,486,036 B | `49a747ca` | Studio 三点菜单删掉导入主题空壳项；加载慢不再自动跳浏览器；设置页新增下载目录；旧内核 WebView 提示 |
| 3.4.44 | 78 | 1,481,940 B | `082d53c5` | 清单地址等纯文本地址不再进 WebView，改为复制 |
| 3.4.43 | 77 | 1,481,940 B | `542ff5cb` | 网页里直接进主题页 |
| 3.4.42 | 76 | 1,481,940 B | `35dddf6e` | 导出即导入，三点菜单加导入入口 |
| 3.4.41 | 75 | 1,477,844 B | `9a913ec0` | 安装包内版本号归位；悬浮按钮改跟手拖动 |
| 3.4.40 | 74 | 1,477,844 B | `3c201b5c` | 提示卡手绘关闭与打开目录 |
| 3.4.39 | 73 | 1,473,748 B | `d1fc5960` | 按钮组收起与拖动 |

更早版本见本仓库 `CHANGELOG.md`（含全 65 版 APK 代码逆向对比：新增/移除的类、方法、权限、组件、资源与文案），或下载 v3.0.0 Release 里的 `EasyTouchM3-legacy-v1.0.0-v2.9.0.zip`。

## 更新检查

客户端读取仓库根目录的 `update.json`，比对 `versionCode`。`minSupportVersionCode` 高于本机时弹窗不可取消。

```json
{
  "versionName": "3.4.45",
  "versionCode": 79,
  "size": 1486036,
  "sha1": "49a747ca48c44e8ea477af8d9bd45129f329e01a",
  "downloadUrl": "https://aka.doubaocdn.com/s/3mtNAnzjST",
  "mirrorUrl": "https://gitee.com/cold-strange/EasyTouch-M3/releases/download/v3.4.45/EasyTouchM3-v3.4.45.apk",
  "notes": "Studio 三点菜单删掉导入主题空壳项；加载慢不再自动跳浏览器；设置页新增下载目录；旧内核 WebView 提示"
}
```

## 签名

全部归档包同一证书，SHA-1 `d6911e02ad848b356f246c747742f4111ce80724`，相邻版本可覆盖安装；降级或换签需先卸载。

## 许可

MIT。项目为对旧版 EasyTouch 的非官方重制，与原作者无隶属关系。
