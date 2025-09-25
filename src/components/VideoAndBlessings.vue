<script setup>
import { ref, onMounted } from 'vue'
import { useRouter } from 'vue-router' 

const router = useRouter()
const videos = ref([])

// 视频数据
const videoList = [
  { id: 1, name: '视频1', thumbnail: '/VideoAndBlessings/videos/video1.mp4', video: 'video1.mp4' },
  { id: 2, name: '视频2', thumbnail: '/VideoAndBlessings/videos/video2.mp4', video: 'video2.mp4' },
  { id: 3, name: '视频3', thumbnail: '/VideoAndBlessings/videos/video3.mp4', video: 'video3.mp4' },
  { id: 4, name: '视频4', thumbnail: '/VideoAndBlessings/videos/video4.mp4', video: 'video4.mp4' }
]

// 点击视频封面跳转到播放页面
const playVideo = (videoName) => {
  // 创建一个新窗口打开视频播放器
  const videoUrl = `/VideoAndBlessings/videos/${videoName}`
  window.open(videoUrl, '_blank')
}

// 处理视频悬停效果
const handleVideoHover = (event) => {
  event.target.play()
}

const handleVideoLeave = (event) => {
  event.target.pause()
  event.target.currentTime = 0
}

// 处理视频加载完成
const handleVideoLoaded = (event) => {
  // 确保视频显示第一帧
  event.target.currentTime = 0.1
}

// 处理视频元数据加载
const handleLoadedMetadata = (event) => {
  // 设置视频显示第一帧
  event.target.currentTime = 0.1
}

onMounted(() => {
  videos.value = videoList
})
</script>

<template>
  <div class="video-container">
    <h2 class="title">『视频祝福』</h2>
    
    <div class="main-content">
      <!-- 左侧视频展示区域 -->
      <div class="video-section">
   
        <div class="video-grid">
          <div 
            v-for="video in videos" 
            :key="video.id"
            class="video-card"
            @click="playVideo(video.video)"
          >
            <div class="video-thumbnail">
              <video 
                :src="video.thumbnail" 
                muted
                preload="metadata"
                class="thumbnail-video"
                @mouseenter="handleVideoHover($event)"
                @mouseleave="handleVideoLeave($event)"
                @loadeddata="handleVideoLoaded($event)"
                @loadedmetadata="handleLoadedMetadata($event)"
                poster=""
              ></video>
              <div class="play-overlay">
                <div class="play-button">▶</div>
              </div>
            </div>
            <div class="video-info">
              <h4 class="video-title">{{ video.name }}</h4>
            </div>
          </div>
        </div>
      </div>
      
      <!-- 右侧空白区域 -->
      <div class="right-section">
        <div class="placeholder">
          <p>右侧内容区域</p>
          <p>待补充...</p>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.video-container {
  width: 100vw;
  min-height: 100vh;
  padding: 2rem;
  margin-left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
}

.title {
  text-align: center;
  font-size: 2.5rem;
  margin-bottom: 3rem;
  font-weight: bold;
}

.main-content {
  display: flex;
  width: 100%;
  max-width: 1400px;
  gap: 3rem;
}

.video-section {
  flex: 1;
  min-width: 0;
}

.right-section {
  flex: 1;
  min-width: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}


.video-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  width: 100%;
}

.video-card {
  background: #1a1a1a;
  border-radius: 15px;
  overflow: hidden;
  transition: all 0.3s ease;
  cursor: pointer;
  border: 1px solid rgba(255, 255, 255, 0.1);
}

.video-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
}

.video-thumbnail {
  position: relative;
  width: 100%;
  height: 180px;
  overflow: hidden;
}

.thumbnail-video {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.video-card:hover .thumbnail-video {
  transform: scale(1.05);
}

.play-overlay {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  transition: opacity 0.3s ease;
}

.video-card:hover .play-overlay {
  opacity: 1;
}

.play-button {
  width: 60px;
  height: 60px;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  color: #1a1a1a;
  transition: all 0.3s ease;
}

.play-button:hover {
  background: white;
  transform: scale(1.1);
}

.video-info {
  padding: 1.5rem;
  text-align: center;
}

.video-title {
  font-size: 1.2rem;
  margin: 0;
  color: rgba(255, 255, 255, 0.9);
}

.placeholder {
  text-align: center;
  color: rgba(255, 255, 255, 0.5);
  font-size: 1.2rem;
  padding: 3rem;
  border: 2px dashed rgba(255, 255, 255, 0.2);
  border-radius: 15px;
  background: rgba(255, 255, 255, 0.02);
}

.placeholder p {
  margin: 0.5rem 0;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .main-content {
    flex-direction: column;
    gap: 2rem;
  }
  
  .video-grid {
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1.5rem;
  }
  
  .title {
    font-size: 2rem;
  }
  
  .video-container {
    padding: 1rem;
  }
}
</style>