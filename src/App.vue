<template>
  <!-- 登录/注册页面 -->
  <AuthPage 
    v-if="!isLoggedIn" 
    @login-success="handleLoginSuccess"
  />
  
  <!-- 主应用内容 -->
  <div class="container" v-else>
    <div class="app-header">
      <h1 class="app-title">S & Y 体 重 管 理</h1>
      <div class="user-info">
        <span class="username">{{ currentUser.username }}</span>
        <button class="logout-btn" @click="logout">退出登录</button>
      </div>
    </div>
    
    <Header 
      @open-settings="isSettingsModalOpen = true"
    />
    
    <SettingsModal 
      v-if="isSettingsModalOpen" 
      @close="isSettingsModalOpen = false"
    />
    
    <div class="content">
      <!-- 数据统计部分 -->
      <StatsSection />
      
      <!-- 图表展示部分 -->
      <ChartSection />
      
      <!-- 数据输入部分 -->
      <InputSection />
      
      <!-- 数据表格部分 -->
      <TableSection />
      
      <!-- 运动记录输入部分 -->
      <ExerciseInputSection />
      
      <!-- 运动记录表格部分 -->
      <ExerciseTableSection />
    </div>
    
    <ImageModal 
      v-if="isImageModalOpen" 
      :image-url="modalImageUrl" 
      @close="closeImageModal"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import AuthPage from './components/AuthPage.vue'
import Header from './components/Header.vue'
import SettingsModal from './components/SettingsModal.vue'
import StatsSection from './components/StatsSection.vue'
import ChartSection from './components/ChartSection.vue'
import InputSection from './components/InputSection.vue'
import ExerciseInputSection from './components/ExerciseInputSection.vue'
import TableSection from './components/TableSection.vue'
import ExerciseTableSection from './components/ExerciseTableSection.vue'
import ImageModal from './components/ImageModal.vue'

// 登录状态管理 - 仅在会话期间有效，刷新页面后需要重新登录
const isLoggedIn = ref(false)
const currentUser = ref({ username: '' })

// 其他状态
const isSettingsModalOpen = ref(false)
const isImageModalOpen = ref(false)
const modalImageUrl = ref('')

// 处理登录成功
function handleLoginSuccess(userData) {
  isLoggedIn.value = true
  currentUser.value = userData
}

// 退出登录
function logout() {
  isLoggedIn.value = false
  currentUser.value = { username: '' }
}

// 关闭图片模态框
const closeImageModal = () => {
  isImageModalOpen.value = false
  modalImageUrl.value = ''
}

// 全局事件总线 - 用于组件间通信
const emitImageModal = (url) => {
  modalImageUrl.value = url
  isImageModalOpen.value = true
}

// 注册全局事件
window.$eventBus = {
  emit: (event, data) => {
    document.dispatchEvent(new CustomEvent(event, { detail: data }))
  },
  on: (event, callback) => {
    document.addEventListener(event, (e) => callback(e.detail))
  }
}

// 监听图片点击事件
window.$eventBus.on('open-image-modal', emitImageModal)
</script>

<style scoped>
.app-header {
  background: linear-gradient(135deg, #2196F3 0%, #21CBF3 100%);
  color: white;
  padding: 20px 30px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-radius: 20px 20px 0 0;
}

.app-title {
  font-size: 1.8em;
  margin: 0;
  font-weight: 700;
}

.user-info {
  display: flex;
  align-items: center;
  gap: 15px;
}

.username {
  font-weight: 600;
  font-size: 1.1em;
}

.logout-btn {
  background: rgba(255, 255, 255, 0.2);
  border: 2px solid white;
  color: white;
  padding: 8px 16px;
  border-radius: 20px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.9em;
  font-weight: 600;
}

.logout-btn:hover {
  background: rgba(255, 255, 255, 0.3);
  transform: translateY(-2px);
}
</style>