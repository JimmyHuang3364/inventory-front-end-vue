<template>
  <main class="signin">
    <section class="brand">
      <div class="brand-text">
        <p class="brand-name">明盛企業社</p>
        <p class="brand-system">倉庫管理系統</p>
      </div>
      <WorkshopShelf class="brand-shelf" />
    </section>

    <section class="panel">
      <form class="signin-form" novalidate @submit.prevent="handleSubmit">
        <h1 class="title">登入</h1>

        <div class="field">
          <label for="inputName">使用者名稱</label>
          <input id="inputName" v-model="name" type="text" name="name" autofocus autocomplete="username" autocapitalize="none" spellcheck="false" :aria-invalid="isNameMissing" :aria-describedby="errorMessage ? 'signinError' : undefined">
        </div>

        <div class="field">
          <label for="inputPassword">密碼</label>
          <div class="password">
            <input id="inputPassword" v-model="password" :type="isPasswordVisible ? 'text' : 'password'" name="password" autocomplete="current-password" :aria-invalid="isPasswordMissing" :aria-describedby="errorMessage ? 'signinError' : undefined">
            <button type="button" class="password-toggle" :aria-label="isPasswordVisible ? '隱藏密碼' : '顯示密碼'" @click="isPasswordVisible = !isPasswordVisible">
              {{ isPasswordVisible ? '隱藏' : '顯示' }}
            </button>
          </div>
        </div>

        <p id="signinError" class="error" role="alert">{{ errorMessage }}</p>

        <button class="submit" type="submit" :disabled="isProcessing">{{ isProcessing ? '登入中…' : '登入' }}</button>
      </form>
    </section>
  </main>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import { useUserStore } from '../stores/userStore'
import authorizationAPI from './../apis/authorization'
import WorkshopShelf from '../components/WorkshopShelf.vue'

const router = useRouter()
const userStore = useUserStore()

const name = ref<string>('')
const password = ref<string>('')
const isProcessing = ref<boolean>(false)
const isPasswordVisible = ref<boolean>(false)
const isNameMissing = ref<boolean>(false)
const isPasswordMissing = ref<boolean>(false)
const errorMessage = ref<string>('')

const handleSubmit = async () => {
  isNameMissing.value = !name.value
  isPasswordMissing.value = !password.value

  if (isNameMissing.value || isPasswordMissing.value) {
    errorMessage.value = '請輸入使用者名稱和密碼。'
    return
  }

  errorMessage.value = ''
  isProcessing.value = true

  try {
    const { data } = await authorizationAPI.signIn({
      name: name.value,
      password: password.value
    })

    if (data.status !== 'success') {
      throw new Error(data.message)
    }

    // 將 token 存放在 localStorage 內
    localStorage.setItem('token', data.token)

    userStore.fetchCurrentUser()

    // 成功登入後轉址到首頁
    router.push('/warehouse/home')
  } catch (error: any) {
    isProcessing.value = false

    // 後端驗證失敗會回 401，其他情況視為連線或伺服器問題
    if (error.response?.status === 401) {
      password.value = ''
      errorMessage.value = '使用者名稱或密碼不正確，請重新輸入。'
    } else {
      errorMessage.value = '無法連線到伺服器，請檢查網路後再試一次。'
    }
  }
}
</script>

<style scoped>
.signin {
  display: grid;
  grid-template-columns: minmax(0, 1.3fr) minmax(400px, 1fr);
  min-height: 100vh;
  min-height: 100dvh;
  background: var(--ms-surface);
  color: var(--ms-ink);
  color-scheme: dark;
  font-family: var(--ms-font);
}

/* 左側：公司名稱與貨架 */
.brand {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 32px;
  overflow: hidden;
  padding: 56px 0;
  background: var(--ms-panel);
  color: var(--ms-ink);
}

.brand-text {
  padding: 0 56px;
}

.brand-text p {
  margin: 0;
}

.brand-name {
  font-size: clamp(40px, 5vw, 72px);
  font-weight: 600;
  letter-spacing: 0.04em;
  line-height: 1.2;
}

.brand-text .brand-system {
  margin-top: 8px;
  font-size: 20px;
}

.brand-shelf {
  height: clamp(320px, 58vh, 560px);
}

/* 右側：登入表單 */
.panel {
  display: flex;
  align-items: center;
  padding: 56px;
}

.signin-form {
  width: 100%;
  max-width: 360px;
}

.title {
  margin: 0 0 32px;
  font-size: 32px;
  font-weight: 600;
}

.field {
  margin-bottom: 20px;
}

.field label {
  display: block;
  margin-bottom: 8px;
  font-size: 16px;
  font-weight: 500;
}

.field input {
  width: 100%;
  height: 48px;
  padding: 0 14px;
  border: 1px solid var(--ms-line);
  border-radius: 8px;
  background: var(--ms-field);
  color: var(--ms-ink);
  font-size: 16px;
}

.field input[aria-invalid='true'] {
  border-color: var(--ms-danger);
  box-shadow: inset 0 0 0 1px var(--ms-danger);
}

.password {
  position: relative;
}

.password input {
  padding-right: 68px;
}

.password-toggle {
  position: absolute;
  top: 2px;
  right: 2px;
  width: 60px;
  height: 44px;
  border: 0;
  border-radius: 6px;
  background: transparent;
  color: var(--ms-ink-soft);
  font-size: 15px;
}

.password-toggle:hover {
  color: var(--ms-ink);
}

/* 預留一行高度，出現錯誤時按鈕不會跳動 */
.error {
  min-height: 24px;
  margin: 0 0 12px;
  color: var(--ms-danger);
  font-size: 15px;
  line-height: 24px;
}

.submit {
  width: 100%;
  height: 52px;
  border: 0;
  border-radius: 8px;
  background: var(--ms-primary);
  color: #fff;
  font-size: 18px;
  font-weight: 600;
}

.submit:hover:not(:disabled),
.submit:active:not(:disabled) {
  background: var(--ms-primary-dark);
}

.submit:disabled {
  opacity: 0.7;
  cursor: wait;
}

.field input:focus,
.password-toggle:focus-visible,
.submit:focus-visible {
  outline: 3px solid var(--ms-focus);
  outline-offset: 1px;
}

@media (max-width: 860px) {
  .signin {
    grid-template-columns: minmax(0, 1fr);
    grid-template-rows: auto 1fr;
  }

  .brand {
    gap: 20px;
    padding: 28px 0 20px;
  }

  .brand-text {
    padding: 0 24px;
  }

  .brand-name {
    font-size: 34px;
  }

  .brand-text .brand-system {
    margin-top: 2px;
    font-size: 16px;
  }

  .brand-shelf {
    height: 230px;
  }

  .panel {
    align-items: flex-start;
    justify-content: center;
    padding: 32px 24px;
  }

  .title {
    margin-bottom: 20px;
    font-size: 26px;
  }
}
</style>
