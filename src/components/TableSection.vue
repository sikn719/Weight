<template>
  <div class="table-section">
    <div style="display: flex; justify-content: space-between; align-items: center;">
      <h2>📋 体重记录历史</h2>
      <div style="display: flex; gap: 10px;">
        <button id="export-data-btn" class="export-btn" @click="exportData">
          💾 导出数据
        </button>
        <button id="import-data-btn" class="export-btn" @click="triggerImport">
          📂 导入数据
        </button>
        <input 
          type="file" 
          id="import-file-input" 
          accept=".json" 
          style="display: none;" 
          @change="importData"
        >
        <button id="export-images-btn" class="export-btn" @click="exportJsonData">
          📤 JSON体重数据
        </button>
        <button id="upload-data-btn" class="export-btn" @click="uploadData">
          📤 上传数据
        </button>
      </div>
    </div>
    <table class="weight-table">
      <thead>
        <tr>
          <th>日期</th>
          <th>人员</th>
          <th>早晨体重(kg)</th>
          <th>晚上体重(kg)</th>
          <th>夜间消耗(kg)</th>
          <th>早餐</th>
          <th>午餐</th>
          <th>晚餐</th>
          <th>操作</th>
        </tr>
      </thead>
      <tbody>
        <tr v-if="groupedRecords.length === 0">
          <td colspan="9" style="text-align: center; color: #999; padding: 40px;">
            暂无记录，请先添加体重数据
          </td>
        </tr>
        <tr v-for="group in groupedRecords" :key="`${group.date}_${group.person}`">
          <td>{{ formatDate(group.date) }}</td>
          <td :class="`person${group.person}`">{{ getUsername(group.person) }}</td>
          <td class="weight-morning">{{ group.morning || '-' }}</td>
          <td class="weight-evening">{{ group.evening || '-' }}</td>
          <td :style="{ color: group.nightConsumption !== '-' ? '#4CAF50' : '' }">
            {{ group.nightConsumption }}
          </td>
          <td>
            <img 
              v-if="group.breakfast" 
              :src="group.breakfast" 
              class="meal-photo-thumbnail" 
              @click="openImageModal(group.breakfast)"
            >
            <span v-else>-</span>
          </td>
          <td>
            <img 
              v-if="group.lunch" 
              :src="group.lunch" 
              class="meal-photo-thumbnail" 
              @click="openImageModal(group.lunch)"
            >
            <span v-else>-</span>
          </td>
          <td>
            <img 
              v-if="group.dinner" 
              :src="group.dinner" 
              class="meal-photo-thumbnail" 
              @click="openImageModal(group.dinner)"
            >
            <span v-else>-</span>
          </td>
          <td>
            <div style="display: flex; gap: 5px;">
              <button 
                class="edit-btn" 
                @click="editRecord(group.date, group.person)"
                style="padding: 5px 10px; font-size: 0.9em;"
              >
                修改
              </button>
              <button 
                class="delete-btn" 
                @click="deleteRecord(group.date, group.person)"
                style="padding: 5px 10px; font-size: 0.9em;"
              >
                删除
              </button>
            </div>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
import { ref, onMounted, watch } from 'vue'

// 分组记录
const groupedRecords = ref([])

// 从localStorage加载体重记录
function loadRecords() {
  const records = JSON.parse(localStorage.getItem('weightRecords') || '[]')
  return records
}

// 保存数据到localStorage
function saveRecords(records) {
  localStorage.setItem('weightRecords', JSON.stringify(records))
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

// 打开图片模态框
function openImageModal(imageUrl) {
  window.$eventBus?.emit('open-image-modal', imageUrl)
}

// 渲染表格
function renderTable() {
  const records = loadRecords()
  
  // 按日期倒序排列
  records.sort((a, b) => new Date(b.date) - new Date(a.date))
  
  // 按日期和人员分组
  const groupedRecordsMap = {}
  records.forEach(record => {
    const key = `${record.date}_${record.person}`
    if (!groupedRecordsMap[key]) {
      groupedRecordsMap[key] = {
        date: record.date,
        person: record.person,
        morning: null,
        evening: null,
        breakfast: null,
        lunch: null,
        dinner: null
      }
    }
    
    // 设置体重数据
    if (record.time === 'morning') {
      groupedRecordsMap[key].morning = record.weight
    } else {
      groupedRecordsMap[key].evening = record.weight
    }
    
    // 设置照片数据（保留第一个上传的照片）
    if (record.breakfast && !groupedRecordsMap[key].breakfast) groupedRecordsMap[key].breakfast = record.breakfast
    if (record.lunch && !groupedRecordsMap[key].lunch) groupedRecordsMap[key].lunch = record.lunch
    if (record.dinner && !groupedRecordsMap[key].dinner) groupedRecordsMap[key].dinner = record.dinner
  })
  
  // 筛选出11月3号及以后的记录
  const filteredRecords = Object.values(groupedRecordsMap).filter(record => {
    const recordDate = new Date(record.date)
    const targetDate = new Date(new Date().getFullYear(), 10, 3) // 设置起始日期为11月3号
    return recordDate >= targetDate
  })
  
  const groupedArray = filteredRecords.sort((a, b) => new Date(b.date) - new Date(a.date))
  
  // 获取用户隐藏设置
  const hideUser1 = localStorage.getItem('hideUser1') === 'true'
  const hideUser2 = localStorage.getItem('hideUser2') === 'true'
  
  // 过滤隐藏用户的记录
  const visibleRecords = groupedArray.filter(record => {
    if ((record.person === '1' && hideUser1) || (record.person === '2' && hideUser2)) {
      return false
    }
    return true
  })
  
  // 为了计算夜间消耗，先创建一个按日期和人员索引的记录映射
  const recordMap = {}
  groupedArray.forEach(g => {
    recordMap[`${g.date}_${g.person}`] = g
  })
  
  // 计算夜间消耗
  const recordsWithConsumption = visibleRecords.map(group => {
    // 计算夜间消耗（早晨体重减去前一天晚上体重）
    let nightConsumption = '-'
    if (group.morning) {
      // 获取前一天的日期
      const currentDate = new Date(group.date)
      const yesterday = new Date(currentDate)
      yesterday.setDate(yesterday.getDate() - 1)
      const yesterdayStr = yesterday.toISOString().split('T')[0] // 格式化为YYYY-MM-DD
      
      // 查找前一天晚上的体重记录
      const yesterdayRecord = recordMap[`${yesterdayStr}_${group.person}`]
      if (yesterdayRecord && yesterdayRecord.evening) {
        // 计算绝对值，夜间消耗不可能为负
        nightConsumption = Math.abs(group.morning - yesterdayRecord.evening).toFixed(1)
      }
    }
    
    return {
      ...group,
      nightConsumption
    }
  })
  
  groupedRecords.value = recordsWithConsumption
}

// 修改记录
function editRecord(date, person) {
  const records = loadRecords()
  
  // 获取该日期和人员的早晨和晚上记录
  const morningRecord = records.find(r => r.date === date && r.person === person && r.time === 'morning')
  const eveningRecord = records.find(r => r.date === date && r.person === person && r.time === 'evening')
  
  // 这里可以实现编辑功能，例如填充到表单中
  alert('编辑功能暂未实现，可在输入表单中手动修改后重新提交')
}

// 删除记录
function deleteRecord(date, person) {
  if (confirm('确定要删除这条记录吗？')) {
    let records = loadRecords()
    records = records.filter(record => !(record.date === date && record.person === person))
    saveRecords(records)
    renderTable()
    
    // 触发全局事件，通知其他组件更新
    window.$eventBus?.emit('record-saved')
  }
}

// 从localStorage加载运动记录
function loadExerciseRecords() {
  const records = JSON.parse(localStorage.getItem('exerciseRecords') || '[]')
  return records
}

// 保存运动记录到localStorage
function saveExerciseRecords(records) {
  localStorage.setItem('exerciseRecords', JSON.stringify(records))
}

// 导出数据
function exportData() {
  const weightRecords = loadRecords()
  const exerciseRecords = loadExerciseRecords()
  
  // 导出包含体重记录和运动记录的完整数据
  const exportData = {
    weightRecords: weightRecords,
    exerciseRecords: exerciseRecords,
    exportDate: new Date().toISOString(),
    version: '1.0'
  }
  
  const dataStr = JSON.stringify(exportData, null, 2)
  const dataBlob = new Blob([dataStr], { type: 'application/json' })
  const url = URL.createObjectURL(dataBlob)
  const link = document.createElement('a')
  link.href = url
  link.download = `体重管理数据_${new Date().toISOString().split('T')[0]}.json`
  link.click()
  URL.revokeObjectURL(url)
}

// 触发导入文件选择
function triggerImport() {
  document.getElementById('import-file-input').click()
}

// 导入数据
function importData(event) {
  const file = event.target.files[0]
  if (!file) return
  
  const reader = new FileReader()
  reader.onload = function(e) {
    try {
      const importedData = JSON.parse(e.target.result)
      
      // 结果统计
      const results = {
        weight: {
          total: 0,
          imported: 0,
          duplicate: 0,
          invalid: 0
        },
        exercise: {
          total: 0,
          imported: 0,
          duplicate: 0,
          invalid: 0
        }
      }
      
      // 1. 处理体重记录
      let weightRecordsToImport = []
      
      // 处理不同的数据格式
      if (Array.isArray(importedData)) {
        weightRecordsToImport = importedData
      } else if (importedData.records && Array.isArray(importedData.records)) {
        // 支持旧格式：{ "records": [...] }
        weightRecordsToImport = importedData.records
      } else if (importedData.weightRecords && Array.isArray(importedData.weightRecords)) {
        // 支持完整格式：{ "weightRecords": [...] }
        weightRecordsToImport = importedData.weightRecords
      }
      
      results.weight.total = weightRecordsToImport.length
      
      // 验证体重记录格式并转换
      const validWeightRecords = []
      weightRecordsToImport.forEach((record) => {
        // 验证必填字段
        if (record.date && record.person && record.time && record.weight !== undefined) {
          // 转换数据类型
          const validRecord = {
            date: String(record.date),
            person: String(record.person),
            time: String(record.time),
            weight: parseFloat(record.weight),
            breakfast: record.breakfast || '',
            lunch: record.lunch || '',
            dinner: record.dinner || ''
          }
          validWeightRecords.push(validRecord)
        } else {
          results.weight.invalid++
        }
      })
      
      // 处理重复体重记录
      const existingWeightRecords = loadRecords()
      const existingWeightKeys = new Set()
      
      // 创建现有体重记录的唯一键集合
      existingWeightRecords.forEach(record => {
        const key = `${record.date}_${record.person}_${record.time}`
        existingWeightKeys.add(key)
      })
      
      // 过滤掉重复体重记录
      const newWeightRecords = []
      validWeightRecords.forEach(record => {
        const key = `${record.date}_${record.person}_${record.time}`
        if (!existingWeightKeys.has(key)) {
          newWeightRecords.push(record)
          existingWeightKeys.add(key) // 防止导入文件中自身的重复
        } else {
          results.weight.duplicate++
        }
      })
      
      // 合并体重记录
      if (newWeightRecords.length > 0) {
        const combinedWeightRecords = [...existingWeightRecords, ...newWeightRecords]
        saveRecords(combinedWeightRecords)
        results.weight.imported = newWeightRecords.length
      }
      
      // 2. 处理运动记录
      if (importedData.exerciseRecords && Array.isArray(importedData.exerciseRecords)) {
        const exerciseRecordsToImport = importedData.exerciseRecords
        results.exercise.total = exerciseRecordsToImport.length
        
        // 验证运动记录格式并转换
        const validExerciseRecords = []
        exerciseRecordsToImport.forEach((record) => {
          // 验证必填字段
          if (record.date && record.person && record.type && record.calories !== undefined) {
            // 转换数据类型
            const validRecord = {
              date: String(record.date),
              person: String(record.person),
              type: String(record.type),
              calories: parseFloat(record.calories),
              note: record.note || ''
            }
            validExerciseRecords.push(validRecord)
          } else {
            results.exercise.invalid++
          }
        })
        
        // 处理重复运动记录
        const existingExerciseRecords = loadExerciseRecords()
        const existingExerciseKeys = new Set()
        
        // 创建现有运动记录的唯一键集合
        existingExerciseRecords.forEach(record => {
          const key = `${record.date}_${record.person}_${record.type}_${record.calories}`
          existingExerciseKeys.add(key)
        })
        
        // 过滤掉重复运动记录
        const newExerciseRecords = []
        validExerciseRecords.forEach(record => {
          const key = `${record.date}_${record.person}_${record.type}_${record.calories}`
          if (!existingExerciseKeys.has(key)) {
            newExerciseRecords.push(record)
            existingExerciseKeys.add(key) // 防止导入文件中自身的重复
          } else {
            results.exercise.duplicate++
          }
        })
        
        // 合并运动记录
        if (newExerciseRecords.length > 0) {
          const combinedExerciseRecords = [...existingExerciseRecords, ...newExerciseRecords]
          saveExerciseRecords(combinedExerciseRecords)
          results.exercise.imported = newExerciseRecords.length
          
          // 触发运动记录更新事件
          window.$eventBus?.emit('exercise-record-saved')
        }
      }
      
      // 更新体重记录表格
      renderTable()
      
      // 触发全局事件，通知其他组件更新
      window.$eventBus?.emit('record-saved')
      
      // 显示导入结果
      let message = `数据导入成功！\n\n`
      
      message += `体重记录：\n`
      message += `  总记录数：${results.weight.total}\n`
      message += `  成功导入：${results.weight.imported}\n`
      message += `  重复记录：${results.weight.duplicate}\n`
      message += `  无效记录：${results.weight.invalid}\n\n`
      
      message += `运动记录：\n`
      message += `  总记录数：${results.exercise.total}\n`
      message += `  成功导入：${results.exercise.imported}\n`
      message += `  重复记录：${results.exercise.duplicate}\n`
      message += `  无效记录：${results.exercise.invalid}`
      
      alert(message)
      
    } catch (error) {
      alert(`导入失败：${error.message}\n请检查JSON文件格式是否正确`)
    }
  }
  reader.readAsText(file)
}

// 导出JSON体重数据
function exportJsonData() {
  const records = loadRecords()
  const dataStr = JSON.stringify(records, null, 2)
  const dataBlob = new Blob([dataStr], { type: 'application/json' })
  const url = URL.createObjectURL(dataBlob)
  const link = document.createElement('a')
  link.href = url
  link.download = 'weight_data.json'
  link.click()
  URL.revokeObjectURL(url)
}

// 上传数据
function uploadData() {
  alert('上传功能暂未实现')
}

// 组件挂载时执行
onMounted(() => {
  renderTable()
  
  // 监听全局事件，当有新记录保存时更新表格
  window.$eventBus?.on('record-saved', renderTable)
  
  // 监听设置更新事件
  window.$eventBus?.on('settings-updated', renderTable)
})
</script>