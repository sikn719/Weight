<template>
  <div class="header">
    <h1> S & Y 体 重 管 理 </h1>
    <p> 你 我 岁 岁 平 安</p>
    <div class="header-info">
      <div class="date-time-container">
        <div id="current-date">{{ currentDate }}</div>
        <div id="holiday-info" class="holiday-info">{{ holidayInfo }}</div>
        <div id="current-time">{{ currentTime }}</div>
      </div>
      <div class="greeting-container">
        <div id="time-greeting" class="time-greeting">{{ greeting }}</div>
      </div>
      <div class="countdown-container">
        <div id="spring-festival-countdown">{{ springFestivalCountdown }}</div>
        <div id="birthday-countdown-1">{{ birthdayCountdown1 }}</div>
        <div id="birthday-countdown-2">{{ birthdayCountdown2 }}</div>
      </div>
    </div>
    <button class="settings-btn" id="settingsBtn" @click="$emit('open-settings')">⚙️</button>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

// 定义emit事件
const emit = defineEmits(['open-settings'])

// 响应式数据
const currentDate = ref('')
const holidayInfo = ref('')
const currentTime = ref('')
const greeting = ref('')
const springFestivalCountdown = ref('')
const birthdayCountdown1 = ref('')
const birthdayCountdown2 = ref('')

// 定时器引用
let timer = null

// 节假日判断函数
function getHolidayInfo(date) {
  const year = date.getFullYear()
  const month = date.getMonth() + 1
  const day = date.getDate()
  const dateStr = `${month}-${day}`
  
  const holidays = {
    '1-1': '元旦',
    '2-14': '情人节',
    '3-8': '妇女节',
    '3-12': '植树节',
    '4-1': '愚人节',
    '5-1': '劳动节',
    '5-4': '青年节',
    '6-1': '儿童节',
    '7-1': '建党节',
    '8-1': '建军节',
    '9-10': '教师节',
    '10-1': '国庆节',
    '12-25': '圣诞节'
  }
  
  // 特殊节日（根据年份变化）
  if (year === 2024) {
    if (month === 2 && day >= 10 && day <= 17) return '春节'
    if (month === 4 && day === 4) return '清明节'
    if (month === 6 && day === 10) return '端午节'
    if (month === 8 && day === 15) return '中秋节'
  }
  
  return holidays[dateStr] || ''
}

// 根据时间生成问候语
function getGreetingByTime() {
  const hour = new Date().getHours()
  
  if (hour >= 5 && hour < 7) {
    return '早安！新的一天开始了'
  } else if (hour >= 7 && hour < 12) {
    return '上午好！保持好心情'
  } else if (hour >= 12 && hour < 14) {
    return '中午好！记得好好吃饭'
  } else if (hour >= 14 && hour < 18) {
    return '下午好！继续加油'
  } else if (hour >= 18 && hour < 21) {
    return '晚上好！今天过得怎么样？'
  } else if (hour >= 21 && hour < 23) {
    return '夜深了，准备休息了吗？'
  } else {
    return '夜已经深了，该睡觉了'
  }
}

// 计算春节倒计时
function calculateSpringFestivalCountdown() {
  const now = new Date()
  const currentYear = now.getFullYear()
  
  // 确定春节日期（2025-2030年的春节日期）
  let springFestivalDate
  if (currentYear === 2025) {
    springFestivalDate = new Date(2025, 0, 29) // 1月29日
  } else if (currentYear === 2026) {
    springFestivalDate = new Date(2026, 1, 17) // 2月17日
  } else if (currentYear === 2027) {
    springFestivalDate = new Date(2027, 1, 6) // 2月6日
  } else if (currentYear === 2028) {
    springFestivalDate = new Date(2028, 0, 26) // 1月26日
  } else if (currentYear === 2029) {
    springFestivalDate = new Date(2029, 1, 13) // 2月13日
  } else if (currentYear === 2030) {
    springFestivalDate = new Date(2030, 1, 3) // 2月3日
  } else {
    // 默认使用2025年春节日期
    springFestivalDate = new Date(2025, 0, 29)
  }
  
  // 如果今年的春节已过，计算明年春节
  if (now > springFestivalDate) {
    const nextYear = currentYear + 1
    if (nextYear === 2026) {
      springFestivalDate = new Date(2026, 1, 17)
    } else if (nextYear === 2027) {
      springFestivalDate = new Date(2027, 1, 6)
    } else if (nextYear === 2028) {
      springFestivalDate = new Date(2028, 0, 26)
    } else if (nextYear === 2029) {
      springFestivalDate = new Date(2029, 1, 13)
    } else if (nextYear === 2030) {
      springFestivalDate = new Date(2030, 1, 3)
    } else {
      springFestivalDate = new Date(nextYear, 0, 29)
    }
    return `距离${nextYear}年春节还有 ${Math.ceil((springFestivalDate - now) / (1000 * 60 * 60 * 24))} 天`
  }
  
  const diffDays = Math.ceil((springFestivalDate - now) / (1000 * 60 * 60 * 24))
  return `距离${currentYear}年春节还有 ${diffDays} 天`
}

// 计算生日倒计时
function calculateBirthdayCountdown(birthdayStr, username) {
  if (!birthdayStr) return ''
  
  const now = new Date()
  
  // 直接解析用户设置的下一次生日日期
  const birthdayDate = new Date(birthdayStr)
  
  // 计算距离下次生日的时间差
  const diffTime = birthdayDate - now
  
  // 如果设置的日期已过期，提示用户更新
  if (diffTime < 0) {
    return `${username}：生日已过，请更新下次生日时间`
  }
  
  const diffDays = Math.ceil(diffTime / (1000 * 60 * 60 * 24))
  
  // 如果今天是生日
  if (diffDays === 0) {
    return `${username}，生日快乐！🎉`
  }
  
  return `距离${username}生日还有 ${diffDays} 天`
}

// 更新生日倒计时
function updateBirthdayCountdown() {
  const birthday1 = localStorage.getItem('birthday1')
  const birthday2 = localStorage.getItem('birthday2')
  const username1 = localStorage.getItem('username1') || '用户1'
  const username2 = localStorage.getItem('username2') || '用户2'
  
  // 更新第一个用户的生日倒计时
  if (birthday1) {
    birthdayCountdown1.value = calculateBirthdayCountdown(birthday1, username1)
  } else {
    birthdayCountdown1.value = ''
  }
  
  // 更新第二个用户的生日倒计时
  if (birthday2) {
    birthdayCountdown2.value = calculateBirthdayCountdown(birthday2, username2)
  } else {
    birthdayCountdown2.value = ''
  }
}

// 更新日期时间
function updateDateTime() {
  const now = new Date()
  
  // 更新问候语
  greeting.value = getGreetingByTime()
  
  // 格式化日期：年月日，星期几
  const year = now.getFullYear()
  const month = now.getMonth() + 1
  const day = now.getDate()
  const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
  const weekday = weekdays[now.getDay()]
  currentDate.value = `${year}年${month}月${day}日  ${weekday}`
  
  // 显示节假日信息
  holidayInfo.value = getHolidayInfo(now) ? `🎯 ${getHolidayInfo(now)}` : ''
  
  // 格式化时间：时分秒
  currentTime.value = now.toLocaleTimeString('zh-CN', { 
    hour: '2-digit', 
    minute: '2-digit', 
    second: '2-digit',
    hour12: false 
  })
  
  // 更新春节倒计时
  springFestivalCountdown.value = calculateSpringFestivalCountdown()
  
  // 更新生日倒计时
  updateBirthdayCountdown()
}

// 组件挂载时执行
onMounted(() => {
  // 初始化更新一次
  updateDateTime()
  
  // 每秒更新一次
  timer = setInterval(updateDateTime, 1000)
  
  // 监听设置更新事件
  window.$eventBus?.on('settings-updated', updateDateTime)
})

// 组件卸载前清理
onBeforeUnmount(() => {
  if (timer) {
    clearInterval(timer)
  }
})
</script>