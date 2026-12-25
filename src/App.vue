<script setup>
import PhoneLogin from './components/PhoneLogin.vue'

// 演示用桩函数，接入真实后端时替换为 fetch/axios 请求
const sendCode = async (phone) => {
  console.log('发送验证码到', phone)
}

const login = async (payload) => {
  console.log('登录提交', payload)
  return payload
}
</script>

<template>
  <PhoneLogin :send-code="sendCode" :login="login" @success="(r) => console.log('登录成功', r)" />
</template>
