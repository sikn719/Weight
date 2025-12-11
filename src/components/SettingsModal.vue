<template>
  <div class="modal" id="settingsModal">  
    <div class="modal-content">   
         <h3>用户设置</h3>  
          <label for="username1">用户1名称:</label> 
           <input type="text" id="username1" maxlength="10" placeholder="请输入用户1名称" v-model="settings.username1"> 
            <label for="height1">用户1身高(cm):</label>  
            <input type="number" id="height1" min="100" max="220" step="0.1" placeholder="请输入身高" v-model.number="settings.height1">
            <label for="target1">用户1目标体重(kg):</label>  
            <input type="number" id="target1" min="30" max="150" step="0.1" placeholder="请输入目标体重" v-model.number="settings.target1"> 
            <label for="birthday1">用户1下一次生日时间:</label>  
            <input type="date" id="birthday1" placeholder="请选择下一次生日时间" v-model="settings.birthday1">  
            <label for="username2">用户2名称:</label>
            <input type="text" id="username2" maxlength="10" placeholder="请输入用户2名称" v-model="settings.username2"> 
            <label for="height2">用户2身高(cm):</label>  
            <input type="number" id="height2" min="100" max="220" step="0.1" placeholder="请输入身高" v-model.number="settings.height2"> 
            <label for="target2">用户2目标体重(kg):</label>  
            <input type="number" id="target2" min="30" max="150" step="0.1" placeholder="请输入目标体重" v-model.number="settings.target2"> 
            <label for="birthday2">用户2下一次生日时间:</label>
            <input type="date" id="birthday2" placeholder="请选择下一次生日时间" v-model="settings.birthday2">
        
        <!-- 新增用户隐藏功能 -->
        <label for="hideUser1">隐藏用户1数据:</label>
        <input type="checkbox" id="hideUser1" v-model="settings.hideUser1">
        <label for="hideUser2">隐藏用户2数据:</label>
        <input type="checkbox" id="hideUser2" v-model="settings.hideUser2">
        <!-- 上传链接设置 -->
        <label for="upload-link">上传链接地址:</label>
        <input type="url" id="upload-link" placeholder="输入网页访问链接" v-model="settings.uploadLink">
        <!-- JSON体重数据指向链接设置 -->
        <label for="json-link">JSON体重数据指向链接:</label>
        <input type="url" id="json-link" placeholder="输入JSON体重数据网页访问链接" v-model="settings.jsonLink">
        <!-- 体重图表设置 -->
        <label for="minWeight">体重最小值(kg):</label>
        <input type="number" id="minWeight" min="30" max="150" step="0.1" placeholder="图表显示的最小体重" v-model.number="settings.minWeight">
        <label for="maxWeight">体重最大值(kg):</label>
        <input type="number" id="maxWeight" min="30" max="150" step="0.1" placeholder="图表显示的最大体重" v-model.number="settings.maxWeight">
        
        <div class="modal-actions">   
          <button class="modal-btn cancel-btn" id="cancelSettings" @click="$emit('close')">取消</button> 
           <button class="modal-btn save-btn" id="saveSettings" @click="saveSettings">保存</button>  
        </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// 定义emit事件
const emit = defineEmits(['close'])

// 设置数据
const settings = ref({
  username1: '',
  height1: '',
  target1: '',
  birthday1: '',
  username2: '',
  height2: '',
  target2: '',
  birthday2: '',
  hideUser1: false,
  hideUser2: false,
  uploadLink: '',
  jsonLink: '',
  minWeight: '',
  maxWeight: ''
})

// 从localStorage加载设置
function loadSettings() {
  const savedSettings = {
    username1: localStorage.getItem('username1') || '',
    height1: localStorage.getItem('height1') || '',
    target1: localStorage.getItem('target1') || '',
    birthday1: localStorage.getItem('birthday1') || '',
    username2: localStorage.getItem('username2') || '',
    height2: localStorage.getItem('height2') || '',
    target2: localStorage.getItem('target2') || '',
    birthday2: localStorage.getItem('birthday2') || '',
    hideUser1: localStorage.getItem('hideUser1') === 'true',
    hideUser2: localStorage.getItem('hideUser2') === 'true',
    uploadLink: localStorage.getItem('uploadLink') || '',
    jsonLink: localStorage.getItem('jsonLink') || '',
    minWeight: localStorage.getItem('minWeight') || '',
    maxWeight: localStorage.getItem('maxWeight') || ''
  }
  
  // 更新设置
  settings.value = savedSettings
}

// 保存设置到localStorage
function saveSettings() {
  localStorage.setItem('username1', settings.value.username1)
  localStorage.setItem('height1', settings.value.height1)
  localStorage.setItem('target1', settings.value.target1)
  localStorage.setItem('birthday1', settings.value.birthday1)
  localStorage.setItem('username2', settings.value.username2)
  localStorage.setItem('height2', settings.value.height2)
  localStorage.setItem('target2', settings.value.target2)
  localStorage.setItem('birthday2', settings.value.birthday2)
  localStorage.setItem('hideUser1', settings.value.hideUser1.toString())
  localStorage.setItem('hideUser2', settings.value.hideUser2.toString())
  localStorage.setItem('uploadLink', settings.value.uploadLink)
  localStorage.setItem('jsonLink', settings.value.jsonLink)
  localStorage.setItem('minWeight', settings.value.minWeight)
  localStorage.setItem('maxWeight', settings.value.maxWeight)
  
  // 触发全局事件，通知其他组件更新
  window.$eventBus?.emit('settings-updated')
  
  // 关闭模态框
  emit('close')
}

// 组件挂载时加载设置
onMounted(() => {
  loadSettings()
})
</script>

<style scoped>
.modal-content {
  max-height: 80vh;
  overflow-y: auto;
  padding-right: 10px;
}

/* 添加滚动条样式 */
.modal-content::-webkit-scrollbar {
  width: 8px;
}

.modal-content::-webkit-scrollbar-track {
  background: #f1f1f1;
  border-radius: 4px;
}

.modal-content::-webkit-scrollbar-thumb {
  background: #888;
  border-radius: 4px;
}

.modal-content::-webkit-scrollbar-thumb:hover {
  background: #555;
}
</style>