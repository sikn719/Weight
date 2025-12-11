<template>
  <div class="chart-section">
    <h2>📈 体重变化趋势</h2>
    <div class="chart-controls">
      <button 
        id="show-all" 
        :class="{ active: chartFilter === 'all' }"
        @click="setChartFilter('all')"
      >显示所有数据</button>
      <button 
        id="show-morning" 
        :class="{ active: chartFilter === 'morning' }"
        @click="setChartFilter('morning')"
      >仅显示早晨数据</button>
      <button 
        id="show-evening" 
        :class="{ active: chartFilter === 'evening' }"
        @click="setChartFilter('evening')"
      >仅显示晚上数据</button>
      <button 
        id="show-shn" 
        :class="{ active: chartFilter === 'shn' }"
        @click="setChartFilter('shn')"
      >仅显示SHN</button>
      <button 
        id="show-yys" 
        :class="{ active: chartFilter === 'yys' }"
        @click="setChartFilter('yys')"
      >仅显示YYS</button>
      <button 
        id="reset-chart"
        @click="resetChart"
      >重置图表</button>
    </div>
    <div class="chart-container">
      <canvas id="weightChart"></canvas>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from 'vue'
import Chart from 'chart.js/auto'

// 图表过滤器
const chartFilter = ref('all')

// 图表实例
let weightChart = null

// 从localStorage加载体重记录
function loadRecords() {
  const records = JSON.parse(localStorage.getItem('weightRecords') || '[]')
  return records
}

// 获取用户名
function getUsername(personId) {
  if (personId === '1') {
    return localStorage.getItem('username1') || 'SHN'
  } else {
    return localStorage.getItem('username2') || 'YYS'
  }
}

// 更新图表
function updateChart() {
  const records = loadRecords()
  
  // 根据过滤条件筛选数据
  let filteredRecords = [...records]
  
  if (chartFilter.value === 'morning') {
    filteredRecords = filteredRecords.filter(record => record.time === 'morning')
  } else if (chartFilter.value === 'evening') {
    filteredRecords = filteredRecords.filter(record => record.time === 'evening')
  } else if (chartFilter.value === 'shn') {
    filteredRecords = filteredRecords.filter(record => record.person === '1')
  } else if (chartFilter.value === 'yys') {
    filteredRecords = filteredRecords.filter(record => record.person === '2')
  }
  
  // 按日期排序
  filteredRecords.sort((a, b) => new Date(a.date) - new Date(b.date))
  
  // 按日期分组，收集每个人的体重数据
  const dataByDate = {}
  filteredRecords.forEach(record => {
    if (!dataByDate[record.date]) {
      dataByDate[record.date] = {
        date: record.date,
        user1: null,
        user2: null
      }
    }
    
    if (record.person === '1') {
      dataByDate[record.date].user1 = record.weight
    } else {
      dataByDate[record.date].user2 = record.weight
    }
  })
  
  // 转换为数组格式
  const chartData = Object.values(dataByDate)
  const labels = chartData.map(item => item.date)
  
  // 准备图表数据
  const datasets = []
  
  // 用户1数据
  const user1Data = chartData.map(item => item.user1)
  if (user1Data.some(value => value !== null)) {
    datasets.push({
      label: getUsername('1'),
      data: user1Data,
      borderColor: '#2196F3',
      backgroundColor: 'rgba(33, 150, 243, 0.1)',
      tension: 0.3,
      fill: false
    })
  }
  
  // 用户2数据
  const user2Data = chartData.map(item => item.user2)
  if (user2Data.some(value => value !== null)) {
    datasets.push({
      label: getUsername('2'),
      data: user2Data,
      borderColor: '#9C27B0',
      backgroundColor: 'rgba(156, 39, 176, 0.1)',
      tension: 0.3,
      fill: false
    })
  }
  
  // 获取图表设置
  const minWeight = parseFloat(localStorage.getItem('minWeight') || '0')
  const maxWeight = parseFloat(localStorage.getItem('maxWeight') || '0')
  
  // 配置图表选项
  const chartOptions = {
    responsive: true,
    maintainAspectRatio: false,
    plugins: {
      legend: {
        position: 'top'
      },
      title: {
        display: false
      },
      tooltip: {
        mode: 'index',
        intersect: false
      }
    },
    scales: {
      y: {
        beginAtZero: false,
        title: {
          display: true,
          text: '体重 (kg)'
        },
        min: minWeight > 0 ? minWeight : undefined,
        max: maxWeight > 0 ? maxWeight : undefined
      },
      x: {
        title: {
          display: true,
          text: '日期'
        }
      }
    }
  }
  
  // 获取canvas元素
  const ctx = document.getElementById('weightChart')
  
  // 如果图表已存在，销毁后重新创建
  if (weightChart) {
    weightChart.destroy()
  }
  
  // 创建新图表
  weightChart = new Chart(ctx, {
    type: 'line',
    data: {
      labels: labels,
      datasets: datasets
    },
    options: chartOptions
  })
}

// 设置图表过滤器
function setChartFilter(filter) {
  chartFilter.value = filter
}

// 重置图表
function resetChart() {
  chartFilter.value = 'all'
  updateChart()
}

// 组件挂载时执行
onMounted(() => {
  // 初始化图表
  updateChart()
  
  // 监听全局事件，当有新记录保存时更新图表
  window.$eventBus?.on('record-saved', updateChart)
  
  // 监听设置更新事件
  window.$eventBus?.on('settings-updated', updateChart)
})

// 组件卸载前清理
onBeforeUnmount(() => {
  // 销毁图表实例
  if (weightChart) {
    weightChart.destroy()
  }
})

// 监听过滤条件变化，更新图表
watch(chartFilter, () => {
  updateChart()
})
</script>