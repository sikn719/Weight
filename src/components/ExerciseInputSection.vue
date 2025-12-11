<template>
  <div class="input-section" style="border-left-color: #FF9800;">
    <h2>🏃 添加运动记录</h2>
    <form id="exercise-form" class="input-form" @submit.prevent="handleSubmit">
      <div class="form-group">
        <label for="exercise-date">运动日期:</label>
        <input type="date" id="exercise-date" v-model="formData.date" required>
      </div>
      <div class="form-group">
        <label for="exercise-person">选择人员:</label>
        <select id="exercise-person" v-model="formData.person" required>
          <option value="1">{{ username1 }}</option>
          <option value="2">{{ username2 }}</option>
        </select>
      </div>
      <div class="form-group">
        <label for="exercise-type">运动项目:</label>
        <input 
          type="text" 
          id="exercise-type" 
          placeholder="例如：跑步、游泳、健身" 
          v-model="formData.type" 
          required
        >
      </div>
      <div class="form-group">
        <label for="exercise-calories">消耗卡路里(kcal):</label>
        <input 
          type="number" 
          id="exercise-calories" 
          step="1" 
          min="0" 
          max="10000" 
          v-model.number="formData.calories" 
          required
        >
      </div>
      <div class="form-group" style="grid-column: 1 / -1;">
        <label for="exercise-note">备注:</label>
        <textarea 
          id="exercise-note" 
          rows="3" 
          placeholder="运动时长、强度等信息..." 
          v-model="formData.note"
        ></textarea>
      </div>
      <button 
        type="submit" 
        class="submit-btn" 
        style="background: linear-gradient(135deg, #FF9800 0%, #FF5722 100%);"
      >
        保存运动记录
      </button>
    </form>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// 表单数据
const formData = ref({
  date: new Date().toISOString().split('T')[0],
  person: '1',
  type: '',
  calories: '',
  note: ''
})

// 用户名
const username1 = ref('SHN')
const username2 = ref('YYS')

// 从localStorage加载运动记录
function loadExerciseRecords() {
  const records = JSON.parse(localStorage.getItem('exerciseRecords') || '[]')
  return records
}

// 保存运动记录到localStorage
function saveExerciseRecords(records) {
  localStorage.setItem('exerciseRecords', JSON.stringify(records))
}

// 提交表单
function handleSubmit() {
  const records = loadExerciseRecords()
  
  // 创建新记录
  const newRecord = {
    ...formData.value
  }
  
  // 添加新记录
  records.push(newRecord)
  
  // 保存到localStorage
  saveExerciseRecords(records)
  
  // 重置表单
  resetForm()
  
  // 提示成功
  alert('运动记录保存成功！')
  
  // 触发全局事件，通知运动记录表格更新
  window.$eventBus?.emit('exercise-record-saved')
}

// 重置表单
function resetForm() {
  formData.value = {
    date: new Date().toISOString().split('T')[0],
    person: '1',
    type: '',
    calories: '',
    note: ''
  }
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