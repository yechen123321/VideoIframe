<script setup lang="ts">
import { ref, computed } from 'vue'
import ThirdPartyLivePlayer from './ThirdPartyLivePlayer.vue'
import LiveStreamPlayer from './LiveStreamPlayer.vue'

type Platform = 'bilibili' | 'douyin' | 'douyin_live' | 'custom'

const platform = ref<Platform>('bilibili')
const bilibiliRoomId = ref('22142427') // 你的示例房间号
const bilibiliMode = ref<'activity-desktop'>('activity-desktop')
const bilibiliMute = ref(true)
const bilibiliQualityUI = ref(true)
const douyinVideoId = ref('7475184613762059539') // 文档示例视频ID（非直播）
const douyinLiveUrl = ref('')
const douyinLiveType = ref<'hls' | 'flv'>('hls')
const douyinLiveMuted = ref(true)
const douyinLiveControls = ref(true)
const customSrc = ref('')

const title = computed(() => {
  if (platform.value === 'bilibili') return `Bilibili 直播房间 ${bilibiliRoomId.value}`
  if (platform.value === 'douyin') return `抖音视频 ${douyinVideoId.value}`
  return '自定义 Iframe'
})

// 计算当前 iframe 源地址，便于在新标签打开检查网络/兼容性
  const previewSrc = computed(() => {
  if (platform.value === 'bilibili') {
    if (bilibiliMode.value === 'activity-desktop') {
      let url = `https://www.bilibili.com/blackboard/live/live-activity-player.html?cid=${encodeURIComponent(bilibiliRoomId.value)}`
      if (bilibiliMute.value) url += `&mute=1`
      if (bilibiliQualityUI.value) url += `&quality=1`
      return url
    }
  }
  if (platform.value === 'douyin') {
    return `https://open.douyin.com/player/video?vid=${encodeURIComponent(douyinVideoId.value)}&autoplay=0`
  }
  if (platform.value === 'douyin_live') {
    return ''
  }
  return customSrc.value
  })
</script>

<template>
  <section>
    <h1>三方播放器嵌入示例</h1>
    <p class="tip">
      - B 站直播：使用官方 H5 播放器 iframe。
      - 抖音：开放平台支持视频 iframe，直播通常不支持直接 iframe。
    </p>

    <div class="controls">
      <label>
        平台：
        <select v-model="platform">
          <option value="bilibili">Bilibili 直播</option>
          <option value="douyin">抖音视频（非直播）</option>
          <option value="douyin_live">抖音直播（自有直播源）</option>
          <option value="custom">自定义 Iframe</option>
        </select>
      </label>

      <template v-if="platform === 'bilibili'">
        <label>
          房间号：
          <input v-model="bilibiliRoomId" placeholder="如 23058" />
        </label>
        <span>使用：活动桌面播放器（推荐桌面浏览器）</span>
        <label>
          静音（更易自动播放）：
          <input type="checkbox" v-model="bilibiliMute" />
        </label>
        <label>
          显示清晰度/线路切换：
          <input type="checkbox" v-model="bilibiliQualityUI" />
        </label>
      </template>

      <template v-else-if="platform === 'douyin'">
        <label>
          视频ID：
          <input v-model="douyinVideoId" placeholder="抖音视频ID" />
        </label>
      </template>

      <template v-else-if="platform === 'douyin_live'">
        <div class="controls-row">
          <label>
            直播源类型：
            <select v-model="douyinLiveType">
              <option value="hls">HLS (m3u8)</option>
              <option value="flv">FLV (live)</option>
            </select>
          </label>
          <label>
            直播源 URL：
            <input v-model="douyinLiveUrl" placeholder="https://example.com/live/stream.m3u8 或 .flv" />
          </label>
          <label>
            静音（更易自动播放）：
            <input type="checkbox" v-model="douyinLiveMuted" />
          </label>
          <label>
            显示原生控制栏：
            <input type="checkbox" v-model="douyinLiveControls" />
          </label>
        </div>
      </template>

      <template v-else>
        <label>
          Iframe 地址：
          <input v-model="customSrc" placeholder="https://..." />
        </label>
      </template>
    </div>

    <template v-if="platform !== 'douyin_live'">
      <ThirdPartyLivePlayer
        :platform="platform"
        :roomId="platform === 'bilibili' ? bilibiliRoomId : undefined"
        :bilibiliMode="platform === 'bilibili' ? bilibiliMode : undefined"
        :bilibiliMute="platform === 'bilibili' ? bilibiliMute : undefined"
        :bilibiliQualityUI="platform === 'bilibili' ? bilibiliQualityUI : undefined"
        :videoId="platform === 'douyin' ? douyinVideoId : undefined"
        :src="platform === 'custom' ? customSrc : undefined"
        :title="title"
      />
    </template>
    <template v-else>
      <LiveStreamPlayer
        :src="douyinLiveUrl"
        :type="douyinLiveType"
        :autoplay="true"
        :muted="douyinLiveMuted"
        :controls="douyinLiveControls"
      />
    </template>

    <div class="note">
      <p>如果出现“NotSupportedError”，在播放器里切换解码策略到 AVC(H.264)，或更换线路。</p>
      <p>提示：live.bilibili.com 的房间页设置了 X-Frame-Options，同源策略下不允许被 iframe 引用，故使用活动播放器地址进行嵌入。</p>
      <p>
        当前源链接：
        <a v-if="previewSrc" :href="previewSrc" target="_blank">在新标签打开</a>
        <span v-else>（抖音直播为自有源播放，不生成官方 iframe 链接）</span>
      </p>
    </div>

    <div class="note">
      <p>
        参考：
        <a href="https://live.bilibili.com/p/html/bilibili-live-player/docs/iframe-h5.html" target="_blank">B 站直播 H5 播放器 iframe</a>
        ，
        <a href="https://developer.open-douyin.com/docs/resource/zh-CN/dop/develop/openapi/video-management/douyin/iframe-player/get-iframe-by-video" target="_blank">抖音视频 IFrame 接口</a>
        （直播需遵守平台规定与 SDK 集成流程）
      </p>
      <p>抖音直播说明：官方不提供公开 iframe。若需官方直播嵌入，请走开放平台/SDK 集成与审核流程；此示例支持播放合法可外链的自有直播源（m3u8/flv）。</p>
    </div>
  </section>
</template>

<style scoped>
section h1 {
  margin: 0 0 8px;
}
.tip {
  margin: 0 0 16px;
  color: #666;
}
.controls {
  display: flex;
  gap: 16px;
  align-items: center;
  flex-wrap: wrap;
  margin-bottom: 16px;
}
.controls label {
  display: flex;
  gap: 8px;
  align-items: center;
}
.controls input {
  width: 240px;
}
.note {
  margin-top: 12px;
  color: #888;
}
</style>