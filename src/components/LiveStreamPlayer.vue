<script setup lang="ts">
import { onMounted, onBeforeUnmount, ref, watch } from 'vue'
import Hls from 'hls.js'
import flvjs from 'flv.js'

type LiveType = 'hls' | 'flv'

const props = defineProps<{
  src: string
  type: LiveType
  autoplay?: boolean
  muted?: boolean
  controls?: boolean
}>()

const videoEl = ref<HTMLVideoElement | null>(null)
let hls: Hls | null = null
let flvPlayer: flvjs.Player | null = null

function destroyPlayers() {
  if (hls) {
    try { hls.destroy() } catch {}
    hls = null
  }
  if (flvPlayer) {
    try { flvPlayer.destroy() } catch {}
    flvPlayer = null
  }
  if (videoEl.value) {
    try { videoEl.value.src = '' } catch {}
  }
}

async function setupSource() {
  const v = videoEl.value
  if (!v || !props.src) return

  destroyPlayers()

  v.muted = !!props.muted
  v.autoplay = !!props.autoplay
  v.controls = !!props.controls

  if (props.type === 'hls') {
    if (Hls.isSupported()) {
      hls = new Hls({
        enableWorker: true,
        lowLatencyMode: true,
        backBufferLength: 30,
      })
      hls.loadSource(props.src)
      hls.attachMedia(v)
      hls.on(Hls.Events.MANIFEST_PARSED, () => {
        if (props.autoplay) v.play().catch(() => {})
      })
    } else if (v.canPlayType('application/vnd.apple.mpegURL')) {
      v.src = props.src
      if (props.autoplay) v.play().catch(() => {})
    } else {
      console.warn('HLS 不受当前浏览器支持')
    }
    return
  }

  if (props.type === 'flv') {
    if (flvjs.isSupported()) {
      flvPlayer = flvjs.createPlayer({
        type: 'flv',
        url: props.src,
        isLive: true,
        cors: true,
        enableStashBuffer: false,
      })
      flvPlayer.attachMediaElement(v)
      flvPlayer.load()
      if (props.autoplay) {
        try { await v.play() } catch {}
      }
    } else {
      console.warn('FLV 不受当前浏览器支持')
    }
  }
}

onMounted(() => {
  setupSource()
})

onBeforeUnmount(() => {
  destroyPlayers()
})

watch(() => [props.src, props.type], () => {
  setupSource()
})
</script>

<template>
  <div class="live-player">
    <video ref="videoEl" playsinline></video>
  </div>
  <div class="live-player-note">
    <small>提示：请确保来源合法且允许跨域播放。部分平台直播源受限，无法直接外链。</small>
  </div>
</template>

<style scoped>
.live-player {
  position: relative;
  width: 100%;
  max-width: 860px;
}
.live-player video {
  width: 100%;
  height: 480px;
  background: #000;
}
.live-player-note {
  margin-top: 6px;
  color: #666;
}
</style>