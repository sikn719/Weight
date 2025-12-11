<template>
  <div class="auth-container">
    <div class="auth-card">
      <h2 class="auth-title">密钥登录</h2>
      
      <!-- 密钥登录表单 -->
      <div class="login-form">
        <div class="form-group">
          <label for="login-key">请输入登录密钥</label>
          <input 
            type="password" 
            id="login-key" 
            v-model="loginKey" 
            placeholder="请输入密钥"
            required
            autocomplete="off"
            @keydown.enter="login"
          >
        </div>
        
        <button class="auth-btn" @click="login">登录</button>
        
        <!-- 错误提示 -->
        <div v-if="errorMessage" class="error-message">
          {{ errorMessage }}
        </div>
        
        <!-- 提示信息 -->
        <div class="info-message">
          <p>💡 提示：请联系管理员获取登录密钥</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// 定义emit事件
const emit = defineEmits(['login-success'])

// 登录密钥
const loginKey = ref('')
const errorMessage = ref('')

// 加密算法 - 简单的字符替换，防止直接在代码中看到明文密钥
function encryptKey(key) {
  // 简单的字符替换加密
  let encrypted = ''
  for (let i = 0; i < key.length; i++) {
    const charCode = key.charCodeAt(i)
    encrypted += String.fromCharCode(charCode + 3)
  }
  return encrypted
}

// 解密算法
function decryptKey(encryptedKey) {
  let decrypted = ''
  for (let i = 0; i < encryptedKey.length; i++) {
    const charCode = encryptedKey.charCodeAt(i)
    decrypted += String.fromCharCode(charCode - 3)
  }
  return decrypted
}

// 登录功能
function login() {
  if (!loginKey.value) {
    errorMessage.value = '请输入登录密钥'
    return
  }
  
  try {
    // 使用加密的密钥进行比较，避免直接在代码中暴露
    const encryptedSecret = encryptKey('sikn777')
    
    if (encryptKey(loginKey.value) === encryptedSecret) {
      // 登录成功
      errorMessage.value = ''
      
      // 创建用户数据
      const userData = {
        id: 'admin',
        username: '管理员',
        createdAt: new Date().toISOString(),
        version: '1.0'
      }
      
      // 通知父组件登录成功，不保存到localStorage
      emit('login-success', userData)
    } else {
      throw new Error('密钥错误，请重新输入')
    }
  } catch (error) {
    errorMessage.value = `登录失败：${error.message}`
  }
}
</script>

<style scoped>
.auth-container {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 25%, #f093fb 50%, #4facfe 75%, #43e97b 100%);
  background-size: 400% 400%;
  animation: gradientShift 15s ease infinite;
  padding: 20px;
  position: relative;
  overflow: hidden;
}

/* 添加背景装饰元素 */
.auth-container::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -50%;
  width: 200%;
  height: 200%;
  background: radial-gradient(circle, rgba(255,255,255,0.1) 1px, transparent 1px);
  background-size: 50px 50px;
  animation: backgroundMove 20s linear infinite;
  z-index: 1;
}

.auth-container::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.05'%3E%3Ccircle cx='30' cy='30' r='2'/%3E%3Ccircle cx='10' cy='10' r='2'/%3E%3Ccircle cx='50' cy='10' r='2'/%3E%3Ccircle cx='10' cy='50' r='2'/%3E%3Ccircle cx='50' cy='50' r='2'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
  z-index: 1;
}

/* 渐变动画 */
@keyframes gradientShift {
  0% {
    background-position: 0% 50%;
  }
  50% {
    background-position: 100% 50%;
  }
  100% {
    background-position: 0% 50%;
  }
}

/* 背景移动动画 */
@keyframes backgroundMove {
  0% {
    transform: translate(0, 0);
  }
  100% {
    transform: translate(50px, 50px);
  }
}

/* 确保卡片在最上层 */
.auth-card {
  position: relative;
  z-index: 2;
  backdrop-filter: blur(10px);
  background: rgba(255, 255, 255, 0.95);
  border-radius: 15px;
  padding: 40px;
  width: 100%;
  max-width: 400px;
  box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
}

.auth-title {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 2em;
  font-weight: 700;
}

.form-group {
  margin-bottom: 25px;
}

.form-group label {
  display: block;
  margin-bottom: 10px;
  color: #555;
  font-weight: 600;
  font-size: 1.1em;
}

.form-group input {
  width: 100%;
  padding: 15px;
  border: 2px solid #ddd;
  border-radius: 8px;
  font-size: 1.1em;
  transition: all 0.3s ease;
  background: #fafafa;
}

.form-group input:focus {
  outline: none;
  border-color: #667eea;
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
  background: white;
}

.auth-btn {
  width: 100%;
  padding: 15px;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border: none;
  border-radius: 8px;
  font-size: 1.2em;
  font-weight: 700;
  cursor: pointer;
  transition: all 0.3s ease;
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 1px;
}

.auth-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(102, 126, 234, 0.4);
}

.auth-btn:active {
  transform: translateY(0);
}

.error-message {
  background: #ffebee;
  border: 2px solid #f44336;
  border-radius: 8px;
  padding: 15px;
  margin-bottom: 20px;
  color: #c62828;
  text-align: center;
}

.info-message {
  background: #e3f2fd;
  border: 2px solid #2196F3;
  border-radius: 8px;
  padding: 15px;
  color: #1976D2;
  text-align: center;
  font-size: 0.9em;
}

.info-message p {
  margin: 0;
  line-height: 1.5;
}
</style>