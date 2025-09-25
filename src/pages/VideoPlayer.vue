<script setup>
import { ref, onMounted, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()

// 获取视频文件名参数
const videoName = computed(() => route.params.videoName)

// 视频控制状态
const isPlaying = ref(false)
const currentTime = ref(0)
const duration = ref(0)
const volume = ref(1)
const isMuted = ref(false)
const isFullscreen = ref(false)

const videoRef = ref(null)

// 视频路径
const videoSrc = computed(() => `/VideoAndBlessings/videos/${videoName.value}`)

// 播放/暂停
const togglePlay = () => {
  if (videoRef.value) {
    if (isPlaying.value) {
      videoRef.value.pause()
    } else {
      videoRef.value.play()
    }
  }
}

// 视频事件处理
const handlePlay = () => {
  isPlaying.value = true
}

const handlePause = () => {
  isPlaying.value = false
}

const handleTimeUpdate = () => {
  if (videoRef.value) {
    currentTime.value = videoRef.value.currentTime
  }
}

const handleLoadedMetadata = () => {
  if (videoRef.value) {
    duration.value = videoRef.value.duration
  }
}

// 进度条控制
const handleProgressClick = (event) => {
  if (videoRef.value && duration.value) {
    const rect = event.currentTarget.getBoundingClientRect()
    const clickX = event.clientX - rect.left
    const percentage = clickX / rect.width
    const newTime = percentage * duration.value
    videoRef.value.currentTime = newTime
  }
}

// 音量控制
const handleVolumeChange = (event) => {
  volume.value = parseFloat(event.target.value)
  if (videoRef.value) {
    videoRef.value.volume = volume.value
    isMuted.value = volume.value === 0
  }
}

const toggleMute = () => {
  if (videoRef.value) {
    if (isMuted.value) {
      videoRef.value.volume = volume.value
      isMuted.value = false
    } else {
      videoRef.value.volume = 0
      isMuted.value = true
    }
  }
}

// 全屏控制
const toggleFullscreen = () => {
  if (videoRef.value) {
    if (!document.fullscreenElement) {
      videoRef.value.requestFullscreen()
      isFullscreen.value = true
    } else {
      document.exitFullscreen()
      isFullscreen.value = false
    }
  }
}

// 返回上一页
const goBack = () => {
  router.go(-1)
}

// 格式化时间
const formatTime = (time) => {
  const minutes = Math.floor(time / 60)
  const seconds = Math.floor(time % 60)
  return `${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`
}

// 进度百分比
const progressPercentage = computed(() => {
  return duration.value ? (currentTime.value / duration.value) * 100 : 0
})

onMounted(() => {
  // 自动播放
  if (videoRef.value) {
    videoRef.value.volume = volume.value
  }
})
</script>

<template>
  <div class="video-player-container">
    <!-- 返回按钮 -->
    <button class="back-button" @click="goBack">
      ← 返回
    </button>
    
    <!-- 视频播放区域 -->
    <div class="video-wrapper">
      <video
        ref="videoRef"
        :src="videoSrc"
        class="video-player"
        @play="handlePlay"
        @pause="handlePause"
        @timeupdate="handleTimeUpdate"
        @loadedmetadata="handleLoadedMetadata"
        @click="togglePlay"
      >
        您的浏览器不支持视频播放
      </video>
      
      <!-- 播放控制覆盖层 -->
      <div class="video-controls" v-if="!isPlaying">
        <button class="play-button-large" @click="togglePlay">
          ▶
        </button>
      </div>
    </div>
    
    <!-- 底部控制栏 -->
    <div class="controls-bar">
      <!-- 进度条 -->
      <div class="progress-container" @click="handleProgressClick">
        <div class="progress-bar">
          <div class="progress-fill" :style="{ width: progressPercentage + '%' }"></div>
        </div>
      </div>
      
      <!-- 控制按钮区域 -->
      <div class="controls-group">
        <!-- 播放/暂停按钮 -->
        <button class="control-button" @click="togglePlay">
          {{ isPlaying ? '⏸' : '▶' }}
        </button>
        
        <!-- 时间显示 -->
        <span class="time-display">
          {{ formatTime(currentTime) }} / {{ formatTime(duration) }}
        </span>
        
        <!-- 音量控制 -->
        <div class="volume-control">
          <button class="control-button" @click="toggleMute">
            {{ isMuted ? '🔇' : '🔊' }}
          </button>
          <input
            type="range"
            min="0"
            max="1"
            step="0.1"
            :value="isMuted ? 0 : volume"
            @input="handleVolumeChange"
            class="volume-slider"
          />
        </div>
        
        <!-- 全屏按钮 -->
        <button class="control-button" @click="toggleFullscreen">
          ⛶
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
.video-player-container {
  width: 100vw;
  height: 100vh;
  background: #000;
  display: flex;
  flex-direction: column;
  position: relative;
}

.back-button {
  position: absolute;
  top: 20px;
  left: 20px;
  z-index: 100;
  background: rgba(0, 0, 0, 0.7);
  color: white;
  border: none;
  padding: 10px 20px;
  border-radius: 5px;
  cursor: pointer;
  font-size: 16px;
  transition: background 0.3s ease;
}

.back-button:hover {
  background: rgba(0, 0, 0, 0.9);
}

.video-wrapper {
  flex: 1;
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
}

.video-player {
  width: 100%;
  height: 100%;
  object-fit: contain;
  cursor: pointer;
}

.video-controls {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(0, 0, 0, 0.3);
}

.play-button-large {
  width: 100px;
  height: 100px;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.9);
  border: none;
  font-size: 40px;
  color: #000;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
}

.play-button-large:hover {
  background: white;
  transform: scale(1.1);
}

.controls-bar {
  background: rgba(0, 0, 0, 0.8);
  padding: 15px 20px;
  display: flex;
  align-items: center;
  gap: 20px;
}

.progress-container {
  flex: 1;
  cursor: pointer;
}

.progress-bar {
  width: 100%;
  height: 6px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 3px;
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: #fff;
  border-radius: 3px;
  transition: width 0.1s ease;
}

.controls-group {
  display: flex;
  align-items: center;
  gap: 15px;
}

.control-button {
  background: none;
  border: none;
  color: white;
  font-size: 20px;
  cursor: pointer;
  padding: 5px;
  border-radius: 3px;
  transition: background 0.3s ease;
}

.control-button:hover {
  background: rgba(255, 255, 255, 0.2);
}

.time-display {
  color: white;
  font-size: 14px;
  min-width: 100px;
  text-align: center;
}

.volume-control {
  display: flex;
  align-items: center;
  gap: 10px;
}

.volume-slider {
  width: 80px;
  height: 4px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 2px;
  outline: none;
  cursor: pointer;
}

.volume-slider::-webkit-slider-thumb {
  appearance: none;
  width: 16px;
  height: 16px;
  background: white;
  border-radius: 50%;
  cursor: pointer;
}

.volume-slider::-moz-range-thumb {
  width: 16px;
  height: 16px;
  background: white;
  border-radius: 50%;
  cursor: pointer;
  border: none;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .controls-bar {
    padding: 10px 15px;
    gap: 15px;
  }
  
  .time-display {
    font-size: 12px;
    min-width: 80px;
  }
  
  .volume-slider {
    width: 60px;
  }
  
  .play-button-large {
    width: 80px;
    height: 80px;
    font-size: 30px;
  }
}
</style>