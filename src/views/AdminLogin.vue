<template>
  <div class="admin-login-container">
    <div class="admin-login-wrapper">
      <div class="admin-login-content">
        <div class="admin-login-header">
          <div class="lock-icon">
            <el-icon :size="48"><Lock /></el-icon>
          </div>
          <h1 class="admin-title">系统管理</h1>
          <p class="admin-subtitle">Management Portal</p>
          <div class="security-notice">
            <el-icon><Warning /></el-icon>
            <span>仅限授权人员访问</span>
          </div>
        </div>
        
        <el-form
          ref="loginFormRef"
          :model="loginForm"
          :rules="loginRules"
          class="admin-login-form"
          @submit.prevent="handleLogin"
        >
          <el-form-item prop="username">
            <el-input
              v-model="loginForm.username"
              placeholder="管理员账号"
              size="large"
              class="admin-input"
            >
              <template #prefix>
                <el-icon class="input-icon"><User /></el-icon>
              </template>
            </el-input>
          </el-form-item>
          
          <el-form-item prop="password">
            <el-input
              v-model="loginForm.password"
              type="password"
              placeholder="密码"
              size="large"
              class="admin-input"
              show-password
              @keyup.enter="handleLogin"
            >
              <template #prefix>
                <el-icon class="input-icon"><Lock /></el-icon>
              </template>
            </el-input>
          </el-form-item>
          
          <el-form-item prop="captcha">
            <Captcha ref="captchaRef" v-model="loginForm.captcha" @verify="handleCaptchaVerify" />
          </el-form-item>
          
          <el-form-item>
            <el-button
              type="primary"
              size="large"
              class="admin-login-button"
              :loading="loading"
              @click="handleLogin"
            >
              <span v-if="!loading">登录系统</span>
              <span v-else>验证中...</span>
            </el-button>
          </el-form-item>
        </el-form>
        
        <div class="admin-login-footer">
          <p class="security-tips">
            <el-icon><InfoFilled /></el-icon>
            系统将记录所有登录行为
          </p>
          <p class="back-link">
            <el-link @click="goToHome">← 返回首页</el-link>
          </p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, reactive } from 'vue'
import { useRouter } from 'vue-router'
import { ElMessage, type FormInstance, type FormRules } from 'element-plus'
import { User, Lock, Warning, InfoFilled } from '@element-plus/icons-vue'
import { useAuthStore } from '@/stores/auth'
import type { UserRole } from '@/types'
import Captcha from '@/components/Captcha.vue'

const router = useRouter()
const authStore = useAuthStore()
const loginFormRef = ref<FormInstance>()
const loading = ref(false)
const captchaValid = ref(false)
const captchaRef = ref<InstanceType<typeof Captcha>>()

const loginForm = reactive({
  username: '',
  password: '',
  role: 'admin' as UserRole,  // 固定为 admin
  captcha: ''
})

const validateUsername = (rule: any, value: string, callback: Function) => {
  if (!value) {
    callback(new Error('请输入管理员账号'))
  } else if (value.length < 3) {
    callback(new Error('账号长度至少3个字符'))
  } else {
    callback()
  }
}

const validatePassword = (rule: any, value: string, callback: Function) => {
  if (!value) {
    callback(new Error('请输入密码'))
  } else if (value.length < 6) {
    callback(new Error('密码长度至少6个字符'))
  } else {
    callback()
  }
}

const validateCaptcha = (rule: any, value: string, callback: Function) => {
  if (!value) {
    callback(new Error('请输入验证码'))
  } else if (!captchaValid.value) {
    callback(new Error('验证码错误'))
  } else {
    callback()
  }
}

const loginRules: FormRules = {
  username: [{ validator: validateUsername, trigger: 'blur' }],
  password: [{ validator: validatePassword, trigger: 'blur' }],
  captcha: [{ validator: validateCaptcha, trigger: 'blur' }]
}

const handleCaptchaVerify = (isValid: boolean) => {
  captchaValid.value = isValid
  if (loginFormRef.value) {
    loginFormRef.value.validateField('captcha')
  }
}

const handleLogin = async () => {
  if (!loginFormRef.value) return
  
  await loginFormRef.value.validate(async (valid) => {
    if (valid) {
      if (!captchaValid.value) {
        ElMessage.error('请先通过验证码验证')
        captchaRef.value?.refresh()
        return
      }
      
      loading.value = true
      try {
        // 先尝试 admin 角色登录（静默模式，不显示错误）
        let loginData = { ...loginForm, role: 'admin' as UserRole }
        let success = await authStore.login(loginData, true)
        const firstAttemptSuccess = success
        
        // 如果 admin 登录失败，尝试 staff 角色
        if (!success) {
          loginData = { ...loginForm, role: 'staff' as UserRole }
          success = await authStore.login(loginData, false) // 这次显示错误消息
        }
        
        if (success) {
          // 如果第一次是静默登录且成功，需要显示成功消息
          if (firstAttemptSuccess) {
            ElMessage.success('登录成功')
          }
          
          if (authStore.isAdmin()) {
            const redirect = router.currentRoute.value.query.redirect as string || undefined
            router.push(redirect || '/admin')
          } else if (authStore.isStaff()) {
            const redirect = router.currentRoute.value.query.redirect as string || undefined
            router.push(redirect || '/staff')
          } else {
            ElMessage.error('您没有管理员或负责人权限')
            if (captchaRef.value) {
              captchaRef.value.refresh()
              loginForm.captcha = ''
              captchaValid.value = false
            }
          }
        } else {
          // 登录失败，刷新验证码
          if (captchaRef.value) {
            captchaRef.value.refresh()
            loginForm.captcha = ''
            captchaValid.value = false
          }
        }
      } catch (error: any) {
        console.error('登录失败:', error)
        // 登录失败，刷新验证码
        if (captchaRef.value) {
          captchaRef.value.refresh()
          loginForm.captcha = ''
          captchaValid.value = false
        }
      } finally {
        loading.value = false
      }
    }
  })
}

const goToHome = () => {
  router.push('/')
}
</script>

<style lang="scss" scoped>
.admin-login-container {
  width: 100%;
  height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  background: linear-gradient(135deg, #0F1419 0%, #1a1f2e 100%);
  position: relative;
  overflow: hidden;
  
  &::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-image: 
      linear-gradient(rgba(59, 130, 246, 0.03) 1px, transparent 1px),
      linear-gradient(90deg, rgba(59, 130, 246, 0.03) 1px, transparent 1px);
    background-size: 40px 40px;
  }
}

.admin-login-wrapper {
  position: relative;
  z-index: 10;
  width: 90%;
  max-width: 420px;
  background: rgba(26, 31, 46, 0.95);
  backdrop-filter: blur(10px);
  border-radius: 16px;
  border: 1px solid rgba(59, 130, 246, 0.2);
  box-shadow: 0 8px 32px rgba(0, 0, 0, 0.5);
}

.admin-login-content {
  padding: 48px 40px;
}

.admin-login-header {
  text-align: center;
  margin-bottom: 36px;
}

.lock-icon {
  width: 80px;
  height: 80px;
  margin: 0 auto 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: rgba(59, 130, 246, 0.1);
  border-radius: 16px;
  border: 1px solid rgba(59, 130, 246, 0.3);
  color: #3B82F6;
}

.admin-title {
  font-size: 28px;
  font-weight: 600;
  color: #FFFFFF;
  margin: 0 0 8px 0;
  letter-spacing: 2px;
}

.admin-subtitle {
  font-size: 13px;
  color: rgba(255, 255, 255, 0.5);
  margin: 0 0 16px 0;
  letter-spacing: 1px;
  text-transform: uppercase;
}

.security-notice {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 6px 16px;
  background: rgba(234, 179, 8, 0.1);
  border: 1px solid rgba(234, 179, 8, 0.3);
  border-radius: 20px;
  font-size: 12px;
  color: #EAB308;
  
  .el-icon {
    font-size: 14px;
  }
}

.admin-login-form {
  width: 100%;
}

.admin-input {
  :deep(.el-input__wrapper) {
    background: rgba(255, 255, 255, 0.05);
    border: 1px solid rgba(59, 130, 246, 0.2);
    border-radius: 8px;
    box-shadow: none;
    transition: all 0.3s ease;
    
    &:hover {
      border-color: rgba(59, 130, 246, 0.4);
    }
    
    &.is-focus {
      border-color: #3B82F6;
      box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
    }
  }
  
  :deep(.el-input__inner) {
    color: #FFFFFF;
    background: transparent;
    
    &::placeholder {
      color: rgba(255, 255, 255, 0.3);
    }
  }
}

.input-icon {
  color: rgba(59, 130, 246, 0.6);
  font-size: 18px;
}

.admin-login-button {
  width: 100%;
  height: 48px;
  font-size: 15px;
  font-weight: 600;
  background: #3B82F6;
  border: none;
  border-radius: 8px;
  color: #FFFFFF;
  transition: all 0.3s ease;
  
  &:hover {
    background: #2563EB;
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(59, 130, 246, 0.4);
  }
  
  &:active {
    transform: translateY(0);
  }
}

.admin-login-footer {
  margin-top: 24px;
  text-align: center;
}

.security-tips {
  font-size: 12px;
  color: rgba(255, 255, 255, 0.4);
  margin: 0 0 12px 0;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  
  .el-icon {
    font-size: 14px;
  }
}

.back-link {
  font-size: 13px;
  margin: 0;
  
  .el-link {
    color: rgba(255, 255, 255, 0.5);
    
    &:hover {
      color: #3B82F6;
    }
  }
}

@media (max-width: 768px) {
  .admin-login-content {
    padding: 40px 30px;
  }
  
  .admin-title {
    font-size: 24px;
  }
  
  .lock-icon {
    width: 64px;
    height: 64px;
    
    .el-icon {
      font-size: 36px;
    }
  }
}
</style>

