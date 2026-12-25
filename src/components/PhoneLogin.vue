<script setup>
import { ref, computed, onUnmounted } from 'vue'

const props = defineProps({
  // async (phone: string) => void
  sendCode: { type: Function, required: true },
  // async ({ phone, code }) => unknown
  login: { type: Function, required: true },
  countdown: { type: Number, default: 60 },
  title: { type: String, default: '手机号登录' },
})

const emit = defineEmits(['success'])

const phone = ref('')
const code = ref('')
const error = ref('')
const sending = ref(false)
const logging = ref(false)
const remaining = ref(0)
let timer = null

const phoneValid = computed(() => /^1[3-9]\d{9}$/.test(phone.value.trim()))
const codeValid = computed(() => /^\d{6}$/.test(code.value.trim()))
const canSendCode = computed(() => phoneValid.value && remaining.value === 0 && !sending.value)
const canLogin = computed(() => phoneValid.value && codeValid.value && !logging.value)

function startCountdown() {
  remaining.value = props.countdown
  timer = setInterval(() => {
    remaining.value -= 1
    if (remaining.value <= 0) {
      clearInterval(timer)
      timer = null
    }
  }, 1000)
}

async function handleSendCode() {
  if (!canSendCode.value) return
  error.value = ''
  sending.value = true
  try {
    await props.sendCode(phone.value.trim())
    startCountdown()
  } catch (e) {
    error.value = e?.message || '验证码发送失败，请重试'
  } finally {
    sending.value = false
  }
}

async function handleLogin() {
  if (!canLogin.value) return
  error.value = ''
  logging.value = true
  try {
    const result = await props.login({
      phone: phone.value.trim(),
      code: code.value.trim(),
    })
    emit('success', result)
  } catch (e) {
    error.value = e?.message || '登录失败，请重试'
  } finally {
    logging.value = false
  }
}

onUnmounted(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <form class="phone-login" @submit.prevent="handleLogin">
    <h2 class="title">{{ title }}</h2>

    <label class="field">
      <span>手机号</span>
      <input
        v-model="phone"
        type="tel"
        inputmode="numeric"
        autocomplete="tel"
        maxlength="11"
        placeholder="请输入 11 位手机号"
        @input="error = ''"
      />
    </label>

    <label class="field">
      <span>验证码</span>
      <div class="code-row">
        <input
          v-model="code"
          type="text"
          inputmode="numeric"
          autocomplete="one-time-code"
          maxlength="6"
          placeholder="请输入 6 位验证码"
          @input="error = ''"
        />
        <button
          type="button"
          class="code-btn"
          :disabled="!canSendCode"
          @click="handleSendCode"
        >
          {{ sending ? '发送中...' : remaining > 0 ? `${remaining}s 后重发` : '获取验证码' }}
        </button>
      </div>
    </label>

    <p v-if="error" class="error" role="alert">{{ error }}</p>

    <button type="submit" class="submit-btn" :disabled="!canLogin">
      {{ logging ? '登录中...' : '登录' }}
    </button>
  </form>
</template>

<style scoped>
.phone-login {
  width: 100%;
  max-width: 360px;
  margin: 0 auto;
  padding: 32px 28px;
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
  box-sizing: border-box;
}

.title {
  margin: 0 0 24px;
  text-align: center;
  font-size: 20px;
  font-weight: 600;
  color: #1f2329;
}

.field {
  display: block;
  margin-bottom: 18px;
  font-size: 14px;
  color: #4e5969;
}

.field > span {
  display: block;
  margin-bottom: 8px;
}

.field input {
  width: 100%;
  height: 40px;
  padding: 0 12px;
  border: 1px solid #dcdfe6;
  border-radius: 6px;
  font-size: 14px;
  box-sizing: border-box;
  outline: none;
  transition: border-color 0.2s;
}

.field input:focus {
  border-color: #1677ff;
}

.code-row {
  display: flex;
  gap: 10px;
}

.code-row input {
  flex: 1;
  min-width: 0;
}

.code-btn {
  flex-shrink: 0;
  min-width: 108px;
  height: 40px;
  padding: 0 10px;
  border: 1px solid #1677ff;
  border-radius: 6px;
  background: #fff;
  color: #1677ff;
  font-size: 13px;
  cursor: pointer;
}

.code-btn:disabled {
  border-color: #dcdfe6;
  color: #a8abb2;
  cursor: not-allowed;
}

.error {
  margin: -6px 0 14px;
  color: #f53f3f;
  font-size: 13px;
}

.submit-btn {
  width: 100%;
  height: 42px;
  border: none;
  border-radius: 6px;
  background: #1677ff;
  color: #fff;
  font-size: 15px;
  cursor: pointer;
}

.submit-btn:disabled {
  background: #a8c7fa;
  cursor: not-allowed;
}
</style>
