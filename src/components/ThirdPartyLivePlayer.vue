<script setup lang="ts">
import { computed } from 'vue'

type Platform = 'bilibili' | 'douyin' | 'custom'

type BilibiliMode = 'activity-desktop'

const props = defineProps<{
  platform: Platform
  roomId?: string
  videoId?: string
  src?: string
  title?: string
  bilibiliMode?: BilibiliMode
  bilibiliMute?: boolean
  bilibiliQualityUI?: boolean
}>()

const iframeSrc = computed(() => {
  if (props.platform === 'bilibili') {
    if (!props.roomId) return ''
    const mode = props.bilibiliMode ?? 'activity-desktop'
    if (mode === 'activity-desktop') {
      // 活动桌面播放器（更适合桌面浏览器）
      let url = `https://www.bilibili.com/blackboard/live/live-activity-player.html?cid=${encodeURIComponent(props.roomId)}`
      if (props.bilibiliMute) url += `&mute=1`
      if (props.bilibiliQualityUI) url += `&quality=1`
      return url
    }
    return ''
  }
  if (props.platform === 'douyin') {
    // 抖音开放平台仅提供视频的 iframe（非直播）
    return props.videoId
      ? `https://open.douyin.com/player/video?vid=${encodeURIComponent(props.videoId)}&autoplay=0`
      : ''
  }
  if (props.platform === 'custom') {
    return props.src ?? ''
  }
  return ''
})
</script>

<template>
  <div class="frame-wrap">
    <iframe
      v-if="iframeSrc"
      :title="title || 'third-party-player'"
      :src="iframeSrc"
      frameborder="0"
      allow="autoplay; encrypted-media; fullscreen"
      allowfullscreen
      referrerpolicy="no-referrer-when-downgrade"
    ></iframe>
    <div v-else class="empty">请填写正确的参数以生成播放器。</div>
  </div>
</template>

<style scoped>
.frame-wrap {
  position: relative;
  width: 100%;
  /* 16:9 比例容器 */
  padding-top: 56.25%;
  background: #111;
  border-radius: 8px;
  overflow: hidden;
}
.frame-wrap iframe {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
.empty {
  position: absolute;
  inset: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #888;
}
</style>