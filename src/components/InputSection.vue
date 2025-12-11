<template>
  <div class="input-section">
    <h2>📝 添加记录</h2>
    <form id="weight-form" class="input-form" @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="record-date">记录日期:</label>
        <input type="date" id="record-date" v-model="formData.date" required>
      </div>
      <div class="form-group">
        <label for="person">选择人员:</label>
        <select id="person" v-model="formData.person" required>
          <option value="1">{{ username1 }}</option>
          <option value="2">{{ username2 }}</option>
        </select>
      </div>
      <div class="form-group">
        <label for="weight-time">体重时间点:</label>
        <select id="weight-time" v-model="formData.time" required>
          <option value="morning">早晨</option>
          <option value="evening">晚上</option>
        </select>
      </div>
      <div class="form-group">
        <label for="weight">体重(kg):</label>
        <input type="number" id="weight" step="0.1" min="30" max="200" v-model.number="formData.weight" required>
      </div>
      
      <div class="meal-photos form-group">
        <label>餐食照片上传:</label>
        <div class="meal-container">
          <div class="meal-item">
            <h4>🍳 早餐</h4>
            <div class="file-upload">
              <div class="file-upload-btn">选择早餐照片</div>
              <input 
                type="file" 
                id="breakfast-photo" 
                accept="image/*" 
                @change="handleFileChange($event, 'breakfast')"
              >
            </div>
            <div class="file-name">{{ fileNames.breakfast }}</div>
            <div class="preview-container">
              <img 
                v-if="previews.breakfast" 
                :src="previews.breakfast" 
                class="preview-img"
              >
            </div>
          </div>
          
          <div class="meal-item">
            <h4>🍽️ 午餐</h4>
            <div class="file-upload">
              <div class="file-upload-btn">选择午餐照片</div>
              <input 
                type="file" 
                id="lunch-photo" 
                accept="image/*" 
                @change="handleFileChange($event, 'lunch')"
              >
            </div>
            <div class="file-name">{{ fileNames.lunch }}</div>
            <div class="preview-container">
              <img 
                v-if="previews.lunch" 
                :src="previews.lunch" 
                class="preview-img"
              >
            </div>
          </div>
          
          <div class="meal-item">
            <h4>🥗 晚餐</h4>
            <div class="file-upload">
              <div class="file-upload-btn">选择晚餐照片</div>
              <input 
                type="file" 
                id="dinner-photo" 
                accept="image/*" 
                @change="handleFileChange($event, 'dinner')"
              >
            </div>
            <div class="file-name">{{ fileNames.dinner }}</div>
            <div class="preview-container">
              <img 
                v-if="previews.dinner" 
                :src="previews.dinner" 
                class="preview-img"
              >
            </div>
          </div>
        </div>
      </div>
      
      <button type="submit" class="submit-btn">保存记录</button>
    </form>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// 表单数据
const formData = ref({
  date: new Date().toISOString().split('T')[0],
  person: '1',
  time: 'morning',
  weight: '',
  breakfast: '',
  lunch: '',
  dinner: ''
})

// 用户名
const username1 = ref('SHN')
const username2 = ref('YYS')

// 文件预览
const previews = ref({
  breakfast: '',
  lunch: '',
  dinner: ''
})

// 文件名
const fileNames = ref({
  breakfast: '未选择文件',
  lunch: '未选择文件',
  dinner: '未选择文件'
})

// 从localStorage加载体重记录
function loadRecords() {
  const records = JSON.parse(localStorage.getItem('weightRecords') || '[]')
  return records
}

// 保存数据到localStorage
function saveRecords(records) {
  localStorage.setItem('weightRecords', JSON.stringify(records))
}

// 图片压缩功能
function compressImage(file, maxWidth = 800, maxHeight = 800, quality = 0.8) {
  return new Promise((resolve) => {
    const reader = new FileReader()
    reader.readAsDataURL(file)
    reader.onload = function(e) {
      const img = new Image()
      img.src = e.target.result
      img.onload = function() {
        let width = img.width
        let height = img.height

        // 调整尺寸
        if (width > height) {
          if (width > maxWidth) {
            height = height * (maxWidth / width)
            width = maxWidth
          }
        } else {
          if (height > maxHeight) {
            width = width * (maxHeight / height)
            height = maxHeight
          }
        }

        // 创建Canvas进行压缩
        const canvas = document.createElement('canvas')
        canvas.width = width
        canvas.height = height
        const ctx = canvas.getContext('2d')
        ctx.drawImage(img, 0, 0, width, height)

        // 转换为Base64
        const compressedDataUrl = canvas.toDataURL(file.type || 'image/jpeg', quality)
        resolve(compressedDataUrl)
      }
    }
  })
}

// 文件选择处理
async function handleFileChange(event, mealType) {
  if (event.target.files && event.target.files[0]) {
    const file = event.target.files[0]
    fileNames.value[mealType] = file.name
    
    // 压缩图片
    const compressedDataUrl = await compressImage(file)
    previews.value[mealType] = compressedDataUrl
    formData.value[mealType] = compressedDataUrl
  }
}

// 提交表单
function handleSubmit() {
  const records = loadRecords()
  
  // 创建新记录
  const newRecord = {
    ...formData.value
  }
  
  // 添加新记录
  records.push(newRecord)
  
  // 保存到localStorage
  saveRecords(records)
  
  // 触发全局事件，通知其他组件更新
  window.$eventBus?.emit('record-saved')
  
  // 重置表单
  resetForm()
  
  // 提示成功
  alert('记录保存成功！')
}

// 重置表单
function resetForm() {
  formData.value = {
    date: new Date().toISOString().split('T')[0],
    person: '1',
    time: 'morning',
    weight: '',
    breakfast: '',
    lunch: '',
    dinner: ''
  }
  
  previews.value = {
    breakfast: '',
    lunch: '',
    dinner: ''
  }
  
  fileNames.value = {
    breakfast: '未选择文件',
    lunch: '未选择文件',
    dinner: '未选择文件'
  }
  
  // 重置文件输入
  document.querySelectorAll('input[type="file"]').forEach(input => {
    input.value = ''
  })
}

// 加载用户名
function loadUsernames() {
  username1.value = localStorage.getItem('username1') || 'SHN'
  username2.value = localStorage.getItem('username2') || 'YYS'
}

// 组件挂载时执行
onMounted(() => {
  loadUsernames()
  
  // 监听设置更新事件
  window.$eventBus?.on('settings-updated', loadUsernames)
})
</script>