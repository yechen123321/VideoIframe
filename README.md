# 抖音 / B 站嵌入与直播播放示例（Vite + Vue 3 + TS）

本项目展示如何在网页中集成第三方视频/直播播放：

- Bilibili 直播：使用官方“活动桌面播放器” iframe（支持静音、清晰度/线路 UI）。
- 抖音视频：使用抖音开放平台提供的视频 iframe（非直播）。
- 抖音直播：不提供公开 iframe，示例通过通用播放器播放“自有直播源”（HLS/FLV）。

本文档说明项目能力、使用方法、限制与合规注意事项。

---

## 快速开始

1) 安装依赖并启动开发服务器：

```bash
npm i
npm run dev
# 打开 http://localhost:5173/
```

2) 打开示例页，按需选择播放平台与参数：

- `Bilibili 直播`：输入房间号（默认示例为 `24466000`），可勾选“静音”“显示清晰度/线路切换”。
- `抖音视频（非直播）`：输入抖音视频 `item_id`（接口参数名常为 `vid`）。
- `抖音直播（自有直播源）`：选择类型（`HLS` 或 `FLV`），填入合法可外链的直播 URL。

---

## 功能概览

### Bilibili 直播（活动桌面播放器 iframe）

- 地址形如：`https://www.bilibili.com/blackboard/live/live-activity-player.html?cid=<roomId>`。
- 追加参数：
  - `mute=1`（静音，提升自动播放成功率）。
  - `quality=1`（显示清晰度/线路切换 UI，便于选择兼容编码与稳定线路）。
- 适配说明：Windows Chrome 对 HEVC/AV1 支持有限，如出现 `NotSupportedError` 或黑屏，请在播放器内切换到 `AVC(H.264)` 并更换线路。

### 抖音视频（官方视频 iframe）

- 使用抖音开放平台的视频 iframe，示例构造：
  - `https://open.douyin.com/player/video?vid=<item_id>&autoplay=0`。
- 仅支持“视频”，不支持“直播”。

### 抖音直播（自有直播源）

- 抖音官方当前不提供公开的“直播” iframe，直播播放链路绑定平台环境与鉴权。
- 示例通过通用播放器播放“自有直播源”（你控制或已获授权的播放地址）：
  - `HLS`：`https://your.cdn/live/room123/index.m3u8`。
  - `FLV`：`https://your.cdn/live/room123.flv`。
- 自有源要求：
  - 允许跨域访问（正确的 CORS 配置）。
  - 无平台专属鉴权限制或已授权外链播放。
  - 合规使用，不侵犯版权或平台条款。

---

## 使用指南（页面操作）

1) 选择平台：
- `Bilibili 直播`：输入房间号，勾选“静音”“清晰度/线路切换”。在播放器内切换到 `AVC(H.264)` 并选稳定线路。
- `抖音视频（非直播）`：输入 `item_id`（`vid`），即可在 iframe 中播放视频。
- `抖音直播（自有直播源）`：
  - 类型 `HLS (m3u8)` 或 `FLV (live)`；
  - 填入播放 URL；
  - 可选“静音（更易自动播放）”“显示原生控制栏”。

2) 当前源链接：
- 示例页会显示“当前源链接”（iframe 方案）。
- 对“抖音直播（自有直播源）”不显示官方 iframe 链接，因为该场景是直接用 `<video>` + `hls.js/flv.js` 播放。

---

## 组件说明

### `src/components/ThirdPartyLivePlayer.vue`
- 统一的 iframe 播放器封装。
- 支持平台：`Bilibili 直播（activity-desktop）`、`抖音视频（官方视频 iframe）`、`自定义 Iframe`。
- Bilibili 参数：
  - `bilibiliMute`：添加 `mute=1`。
  - `bilibiliQualityUI`：添加 `quality=1`。

### `src/components/LiveStreamPlayer.vue`
- 通用直播播放器，支持 `HLS` 与 `FLV`。
- 基于 `hls.js` 与 `flv.js`：
  - 桌面 Chrome 播放 HLS 依赖 `hls.js`；Safari/iOS 原生支持 HLS。
  - FLV 依赖浏览器 `MediaSource`，部分移动端不支持，优先使用 HLS。
- 支持 `autoplay`、`muted`、`controls`。

### `src/components/EmbedDemo.vue`
- 示例页与控制面板：平台选择、参数输入、当前源链接展示与播放器渲染。
- 默认 Bilibili 使用活动桌面播放器；抖音视频用官方 iframe；抖音直播用通用播放器播放自有源。

---

## 兼容性与常见问题

- `X-Frame-Options / frame-ancestors`：
  - B 站房间页 `live.bilibili.com` 设置了同源策略，不能被第三方 iframe。
  - 使用官方“活动桌面播放器”地址进行嵌入。
- `NotSupportedError`（常见于 HEVC/AV1 不兼容）：
  - Windows Chrome 常不支持 HEVC/AV1；在 B 站播放器内切换到 `AVC(H.264)`。
- 自动播放与 `AbortError`：
  - 浏览器自动播放策略要求静音，建议开启 `mute=1`；`AbortError` 多为正常的播放承诺在切换/暂停中的中断。
- 网络异常（如 `ERR_CONNECTION_RESET`、`403`）：
  - 线路/CDN/鉴权问题；尝试换线路、检查源地址权限与跨域设置。
- 跨域与防盗链：
  - 自有源需配置允许跨域访问；若来源为平台专属鉴权地址，通常不可直接外链播放。

---

## 合规与授权

- 请确保你拥有播放源的版权或使用授权。
- 遵守各平台的服务条款与技术规范，不绕过平台鉴权与防盗链策略。
- 若需“官方抖音直播”嵌入，建议走开放平台/SDK 集成与审核流程。

---

## 扩展建议

- 添加“抖音官方直播 SDK 集成占位”，列接入步骤与所需资料。
- 增加“线路诊断/自动重试”按钮，提升非稳定直播的体验。
- 支持更多平台的官方 iframe 或 SDK（快手/虎牙/斗鱼等）。

---

## 目录结构

```
src/
  components/
    EmbedDemo.vue            # 示例页控制面板与播放器切换
    ThirdPartyLivePlayer.vue # 统一 iframe 播放器（B 站活动桌面、抖音视频、Custom）
    LiveStreamPlayer.vue     # 通用直播播放器（HLS/FLV，自有源）
  App.vue
  main.ts
```

---

## 参考链接

- B 站直播 H5 播放器 iframe 文档：
  - `https://live.bilibili.com/p/html/bilibili-live-player/docs/iframe-h5.html`
- 抖音视频 IFrame 接口文档：
  - `https://developer.open-douyin.com/docs/resource/zh-CN/dop/develop/openapi/video-management/douyin/iframe-player/get-iframe-by-video`


This template should help get you started developing with Vue 3 and TypeScript in Vite. The template uses Vue 3 `<script setup>` SFCs, check out the [script setup docs](https://v3.vuejs.org/api/sfc-script-setup.html#sfc-script-setup) to learn more.

Learn more about the recommended Project Setup and IDE Support in the [Vue Docs TypeScript Guide](https://vuejs.org/guide/typescript/overview.html#project-setup).
