<template>
  <!-- 外包中的項目，可以直接回廠。用在庫存總覽的「外包中」分頁和料卡 -->
  <ul class="items">
    <li v-for="item in sortedItems" :key="item.id">
      <div class="summary">
        <div class="what">
          <p class="title">
            <button v-if="showPart" type="button" class="part" @click="$emit('open', keyOf(item))">{{ partOf(item).name }}</button>
            <span class="amount">{{ format(item.quantity) }} 個</span>
          </p>
          <p class="where">{{ item.PartnerFactory?.name }}，{{ item.ProductionProcessItem?.processName }}</p>
          <p v-if="item.note" class="where">{{ item.note }}</p>
        </div>
        <span class="days">{{ daysOut(item) }}<small>{{ dispatchDate(item) }} 發包</small></span>
        <button type="button" class="ms-button ms-button--small" :aria-expanded="openId === item.id" :disabled="isSaving" @click="toggle(item)">回廠</button>
      </div>

      <form v-if="openId === item.id" class="return-form" @submit.prevent="submit(item)">
        <label class="ms-field">
          <span>回廠後放到哪個品番</span>
          <input v-model.trim="destination" type="text" class="ms-input" :list="`return-to-${item.id}`" @input="error = ''" @keydown.enter.prevent>
          <datalist :id="`return-to-${item.id}`">
            <option v-for="target in targets" :key="target.key" :value="target.part.name"></option>
          </datalist>
        </label>
        <p v-if="error" class="error" role="alert">{{ error }}</p>
        <p v-else-if="target" class="preview"><span>{{ target.part.name }}</span><strong>{{ format(target.part.quantity) }} → {{ format(target.part.quantity + item.quantity) }}</strong></p>
        <p v-else-if="destination" class="error">找不到「{{ destination }}」這個品番。</p>
        <button type="submit" class="ms-button ms-button--primary" :disabled="isSaving || !target">{{ isSaving ? '存檔中…' : `回廠 ${format(item.quantity)}` }}</button>
      </form>
    </li>
  </ul>
</template>

<script setup>
import { computed, ref } from 'vue'
import warehouseAPI from '../apis/warehouse'
import { ToastBottom } from '../utils/helpers'

const props = defineProps({
  items: { type: Array, required: true },
  targets: { type: Array, required: true }, // 所有部品和子部品：{ key, part, isSub }
  showPart: { type: Boolean, default: false }
})
const emit = defineEmits(['open', 'changed'])

const openId = ref(null)
const destination = ref('')
const error = ref('')
const isSaving = ref(false)

const format = number => Number(number).toLocaleString('en-US')
const partOf = item => item.PartNumber || item.SubPartNumber || {}
const keyOf = item => item.PartNumber ? `part-${item.PartNumber.id}` : `sub-${item.SubPartNumber?.id}`
const target = computed(() => props.targets.find(item => item.part.name === destination.value))

// 出去最久的排最上面
const sortedItems = computed(() => [...props.items].sort((a, b) => new Date(a.actionDate) - new Date(b.actionDate)))

const daysOut = item => {
  const days = Math.round((new Date().setHours(0, 0, 0, 0) - new Date(item.actionDate).setHours(0, 0, 0, 0)) / 86400000)
  return days > 0 ? `已 ${days} 天` : '今天'
}
const dispatchDate = item => {
  const date = new Date(item.actionDate)
  return `${date.getMonth() + 1}/${date.getDate()}`
}

const toggle = item => {
  openId.value = openId.value === item.id ? null : item.id
  destination.value = partOf(item).name || ''
  error.value = ''
}

const submit = async item => {
  if (isSaving.value || !target.value) return
  const { part, isSub } = target.value
  isSaving.value = true
  error.value = ''

  // 後端會先加庫存、才檢查這筆外包還在不在，重複回廠會多加一次，所以送出前先確認
  try {
    const { data } = await warehouseAPI.Outsourcinglist.get()
    if (data.status !== 'success') throw new Error()
    if (!data.outsourcinglists.some(latest => latest.id === item.id)) {
      ToastBottom.fire({ icon: 'warning', title: '這筆外包已經回廠或刪除，沒有重複加庫存。' })
      isSaving.value = false
      emit('changed', item.id)
      return
    }
  } catch (e) {
    error.value = '連線失敗，還沒有存檔。請再試一次。'
    isSaving.value = false
    return
  }

  const formData = new FormData()
  formData.append('partNumberId', part.id)
  formData.append('quantity', item.quantity)
  formData.append('isSub', isSub)
  try {
    const { data } = await warehouseAPI.Outsourcinglist.done(item.id, formData)
    if (data.status !== 'success') throw new Error()
    ToastBottom.fire({ icon: 'success', title: `${part.name} 已回廠 ${format(item.quantity)}` })
    openId.value = null
    emit('changed', item.id)
  } catch (e) {
    error.value = '無法確認有沒有存檔。請先看庫存和紀錄，沒有增加再重新回廠。'
    emit('changed')
  }
  isSaving.value = false
}
</script>

<style scoped>
.items {
  margin: 0;
  padding: 0;
  list-style: none;
}

.items li {
  padding: 12px 0;
  border-bottom: 1px solid var(--ms-divider);
}

.summary {
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto auto;
  align-items: center;
  gap: 12px;
}

p {
  margin: 0;
}

.title {
  display: flex;
  flex-wrap: wrap;
  gap: 0 10px;
}

.part {
  padding: 0;
  border: 0;
  background: none;
  color: var(--ms-ink);
  font-weight: 600;
  text-align: left;
  text-decoration: underline;
  text-decoration-color: var(--ms-line);
  text-underline-offset: 4px;
}

.part:hover {
  text-decoration-color: var(--ms-ink);
}

.part:focus-visible {
  outline: 3px solid var(--ms-focus);
  outline-offset: 2px;
}

.amount,
.days,
.preview {
  font-variant-numeric: tabular-nums;
}

.where,
.days small {
  color: var(--ms-ink-soft);
  font-size: 14px;
}

.days {
  text-align: right;
  white-space: nowrap;
}

.days small {
  display: block;
}

.return-form {
  display: grid;
  gap: 10px;
  margin-top: 12px;
}

.preview {
  display: flex;
  justify-content: space-between;
  gap: 12px;
}

.error {
  color: var(--ms-danger);
}
</style>
