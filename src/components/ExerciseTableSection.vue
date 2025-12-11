<template>
  <div class="table-section">
    <h2>💪 运动记录历史</h2>
    <table class="weight-table">
      <thead>
        <tr>
          <th>日期</th>
          <th>人员</th>
          <th>运动项目</th>
          <th>消耗卡路里(kcal)</th>
          <th>备注</th>
          <th>操作</th>
        </tr>
      </thead>
      <tbody>
        <tr v-if="exerciseRecords.length === 0">
          <td colspan="6" style="text-align: center; color: #999; padding: 40px;">
            暂无运动记录，请先添加运动数据
          </td>
        </tr>
        <tr v-for="record in exerciseRecords" :key="record.id || `${record.date}_${record.person}_${record.type}`">
          <td>{{ formatDate(record.date) }}</td>
          <td :class="`person${record.person}`">{{ getUsername(record.person) }}</td>
          <td>{{ record.type }}</td>
          <td>{{ record.calories }}</td>
          <td>{{ record.note || '-' }}</td>
          <td>
            <button 
              class="delete-btn" 
              @click="deleteExerciseRecord(record)"
              style="
                background: #f44336;
                color: white;
                border: none;
                padding: 6px 12px;
                border-radius: 6px;
                cursor: pointer;
                transition: background 0.3s ease;
              "
            >
              删除
            </button>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

// 运动记录
const exerciseRecords = ref([])

// 从localStorage加载运动记录
function loadExerciseRecords() {
  const records = JSON.parse(localStorage.getItem('exerciseRecords') || '[]')
  return records
}

// 保存运动记录到localStorage
function saveExerciseRecords(records) {
  localStorage.setItem('exerciseRecords', JSON.stringify(records))
}

// 获取用户名
function getUsername(personId) {
  if (personId === '1') {
    return localStorage.getItem('username1') || 'SHN'
  } else {
    return localStorage.getItem('username2') || 'YYS'
  }
}

// 格式化日期
function formatDate(dateStr) {
  const date = new Date(dateStr)
  return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')}`
}

// 渲染运动记录表格
function renderExerciseTable() {
  const records = loadExerciseRecords()
  
  // 按日期倒序排列
  records.sort((a, b) => new Date(b.date) - new Date(a.date))
  
  // 获取用户隐藏设置
  const hideUser1 = localStorage.getItem('hideUser1') === 'true'
  const hideUser2 = localStorage.getItem('hideUser2') === 'true'
  
  // 过滤隐藏用户的记录
  const visibleRecords = records.filter(record => {
    if ((record.person === '1' && hideUser1) || (record.person === '2' && hideUser2)) {
      return false
    }
    return true
  })
  
  exerciseRecords.value = visibleRecords
}

// 删除运动记录
function deleteExerciseRecord(recordToDelete) {
  if (confirm('确定要删除这条运动记录吗？')) {
    let records = loadExerciseRecords()
    records = records.filter(record => {
      // 比较关键属性来确定要删除的记录
      return !(record.date === recordToDelete.date && 
              record.person === recordToDelete.person && 
              record.type === recordToDelete.type && 
              record.calories === recordToDelete.calories)
    })
    saveExerciseRecords(records)
    renderExerciseTable()
  }
}

// 组件挂载时执行
onMounted(() => {
  // 初始化渲染表格
  renderExerciseTable()
  
  // 监听全局事件，当有新运动记录保存时更新表格
  window.$eventBus?.on('exercise-record-saved', renderExerciseTable)
  
  // 监听设置更新事件
  window.$eventBus?.on('settings-updated', renderExerciseTable)
})
</script>