<template>
  <div class="stats-section">
    <h2>📊 体重统计</h2>
    <div class="stats-users-container">
      <div class="user-stats-section" id="user-stats-1" v-if="!hideUser1">
        <h3>{{ userTitle1 }}</h3>
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-value person1">{{ currentWeight1 }}</div>
            <div class="stat-label" id="stat-label1">当前体重(kg)</div>
          </div>
          <div class="stat-card">
            <div class="stat-value person1" :style="{ color: weightChange1Color }">
              {{ weightChange1 >= 0 ? '+' + weightChange1 : weightChange1 }}
            </div>
            <div class="stat-label" id="stat-label2">体重变化(kg)</div>
          </div>
          <div class="stat-card">
            <div class="stat-value person1" :style="{ color: bmiStatus1Color }">
              {{ bmi1 }}
            </div>
            <div class="stat-status" :style="{ color: bmiStatus1Color }">
              {{ bmiStatus1 }}
            </div>
            <div class="stat-label" id="stat-label3">BMI指数</div>
          </div>
          <div class="stat-card">
            <div class="stat-value person1" :style="{ color: targetRemaining1Color }">
              {{ targetRemaining1 }}
            </div>
            <div class="stat-label" id="stat-label-target1">目标剩余(kg)</div>
          </div>
        </div>
      </div>
      
      <div class="user-stats-section" id="user-stats-2" v-if="!hideUser2">
        <h3>{{ userTitle2 }}</h3>
        <div class="stats-grid">
          <div class="stat-card">
            <div class="stat-value person2">{{ currentWeight2 }}</div>
            <div class="stat-label" id="stat-label4">当前体重(kg)</div>
          </div>
          <div class="stat-card">
            <div class="stat-value person2" :style="{ color: weightChange2Color }">
              {{ weightChange2 >= 0 ? '+' + weightChange2 : weightChange2 }}
            </div>
            <div class="stat-label" id="stat-label5">体重变化(kg)</div>
          </div>
          <div class="stat-card">
            <div class="stat-value person2" :style="{ color: bmiStatus2Color }">
              {{ bmi2 }}
            </div>
            <div class="stat-status" :style="{ color: bmiStatus2Color }">
              {{ bmiStatus2 }}
            </div>
            <div class="stat-label" id="stat-label6">BMI指数</div>
          </div>
          <div class="stat-card">
            <div class="stat-value person2" :style="{ color: targetRemaining2Color }">
              {{ targetRemaining2 }}
            </div>
            <div class="stat-label" id="stat-label-target2">目标剩余(kg)</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, watch, onMounted } from 'vue'

// 响应式数据
const currentWeight1 = ref('0.0')
const weightChange1 = ref('0.0')
const weightChange1Color = ref('#333')
const bmi1 = ref('0.0')
const bmiStatus1 = ref('')
const bmiStatus1Color = ref('#333')
const targetRemaining1 = ref('0.0')
const targetRemaining1Color = ref('#333')

const currentWeight2 = ref('0.0')
const weightChange2 = ref('0.0')
const weightChange2Color = ref('#333')
const bmi2 = ref('0.0')
const bmiStatus2 = ref('')
const bmiStatus2Color = ref('#333')
const targetRemaining2 = ref('0.0')
const targetRemaining2Color = ref('#333')

const hideUser1 = ref(false)
const hideUser2 = ref(false)
const userTitle1 = ref('用户1')
const userTitle2 = ref('用户2')

// 从localStorage加载体重记录
function loadRecords() {
  const records = JSON.parse(localStorage.getItem('weightRecords') || '[]')
  return records
}

// 计算BMI指数
function calculateBMI(weight, height) {
  if (!weight || !height) return '0.0'
  const heightInMeters = height / 100
  return (weight / (heightInMeters * heightInMeters)).toFixed(1)
}

// 获取BMI评价
function getBMIStatus(bmi) {
  bmi = parseFloat(bmi)
  if (bmi < 18.5) return { text: '偏瘦', color: '#2196F3' }
  if (bmi < 24) return { text: '正常', color: '#4CAF50' }
  if (bmi < 28) return { text: '超重', color: '#FF9800' }
  return { text: '肥胖', color: '#f44336' }
}

// 更新统计信息
function updateStats() {
  const records = loadRecords()
  
  // 获取用户设置
  const height1 = parseFloat(localStorage.getItem('height1') || '0')
  const target1 = parseFloat(localStorage.getItem('target1') || '0')
  const height2 = parseFloat(localStorage.getItem('height2') || '0')
  const target2 = parseFloat(localStorage.getItem('target2') || '0')
  
  // 更新用户标题
  userTitle1.value = localStorage.getItem('username1') || '用户1'
  userTitle2.value = localStorage.getItem('username2') || '用户2'
  
  // 更新用户隐藏设置
  hideUser1.value = localStorage.getItem('hideUser1') === 'true'
  hideUser2.value = localStorage.getItem('hideUser2') === 'true'
  
  // 初始化统计显示
  currentWeight1.value = '0.0'
  weightChange1.value = '0.0'
  weightChange1Color.value = '#333'
  bmi1.value = '0.0'
  bmiStatus1.value = ''
  bmiStatus1Color.value = '#333'
  targetRemaining1.value = '0.0'
  targetRemaining1Color.value = '#333'
  
  currentWeight2.value = '0.0'
  weightChange2.value = '0.0'
  weightChange2Color.value = '#333'
  bmi2.value = '0.0'
  bmiStatus2.value = ''
  bmiStatus2Color.value = '#333'
  targetRemaining2.value = '0.0'
  targetRemaining2Color.value = '#333'
  
  if (records.length === 0) {
    return
  }
  
  // 分别处理两个人的数据
  for (let personId = 1; personId <= 2; personId++) {
    const personRecords = records.filter(record => record.person === personId.toString())
    if (personRecords.length === 0) continue
    
    // 按日期排序
    const sortedRecords = [...personRecords].sort((a, b) => new Date(a.date) - new Date(b.date))
    
    // 获取最新记录
    const latestRecords = sortedRecords.filter(r => r.date === sortedRecords[sortedRecords.length - 1].date)
    let currentWeight = null
    
    // 优先使用晚上体重，如果没有则使用早晨体重
    const latestEvening = latestRecords.find(r => r.time === 'evening')
    const latestMorning = latestRecords.find(r => r.time === 'morning')
    
    if (latestEvening) currentWeight = latestEvening.weight
    else if (latestMorning) currentWeight = latestMorning.weight
    
    // 获取最早记录
    const earliestRecords = sortedRecords.filter(r => r.date === sortedRecords[0].date)
    let startWeight = null
    
    // 优先使用早晨体重，如果没有则使用晚上体重
    const earliestMorning = earliestRecords.find(r => r.time === 'morning')
    const earliestEvening = earliestRecords.find(r => r.time === 'evening')
    
    if (earliestMorning) startWeight = earliestMorning.weight
    else if (earliestEvening) startWeight = earliestEvening.weight
    
    if (currentWeight && startWeight) {
      const weightChange = (currentWeight - startWeight).toFixed(1)
      const height = personId === 1 ? height1 : height2
      const target = personId === 1 ? target1 : target2
      const bmi = calculateBMI(currentWeight, height)
      const bmiStatus = getBMIStatus(bmi)
      // 目标剩余只显示绝对值，去掉正负号
      const targetRemaining = target ? Math.abs(currentWeight - target).toFixed(1) : '0.0'
      
      // 设置颜色
      const weightChangeColor = parseFloat(weightChange) >= 0 ? '#f44336' : '#4CAF50'
      const targetRemainingColor = parseFloat(targetRemaining) >= 0 ? '#f44336' : '#4CAF50'
      
      // 更新对应用户的统计信息
      if (personId === 1) {
        currentWeight1.value = currentWeight.toFixed(1)
        weightChange1.value = weightChange
        weightChange1Color.value = weightChangeColor
        bmi1.value = bmi
        bmiStatus1.value = bmiStatus.text
        bmiStatus1Color.value = bmiStatus.color
        targetRemaining1.value = targetRemaining
        targetRemaining1Color.value = targetRemainingColor
      } else {
        currentWeight2.value = currentWeight.toFixed(1)
        weightChange2.value = weightChange
        weightChange2Color.value = weightChangeColor
        bmi2.value = bmi
        bmiStatus2.value = bmiStatus.text
        bmiStatus2Color.value = bmiStatus.color
        targetRemaining2.value = targetRemaining
        targetRemaining2Color.value = targetRemainingColor
      }
    }
  }
}

// 监听存储变化
function handleStorageChange() {
  updateStats()
}

// 组件挂载时执行
onMounted(() => {
  updateStats()
  
  // 监听localStorage变化
  window.addEventListener('storage', handleStorageChange)
  
  // 监听全局事件，当有新记录保存时更新统计
  window.$eventBus?.on('record-saved', updateStats)
  
  // 监听设置更新事件
  window.$eventBus?.on('settings-updated', updateStats)
})
</script>