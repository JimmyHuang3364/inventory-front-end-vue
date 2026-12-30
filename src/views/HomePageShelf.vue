<template>
  <!-- 備用版面，目前沒有使用。要換回來時，把 router 的 warehouse-home 指到這個檔案 -->
  <!-- 庫存總覽：左邊貨架依客戶分層，點部品後右邊顯示它的料卡 -->
  <div class="stock">
    <header class="toolbar">
      <h1>庫存總覽</h1>
      <input v-model="keyword" type="search" class="ms-input search" placeholder="找品番或品名" aria-label="找品番或品名">
      <button type="button" class="ms-button low-toggle" :aria-pressed="onlyLow" @click="onlyLow = !onlyLow">只看不足 {{ lowCount }}</button>
      <router-link v-if="!status" :to="{ name: 'warehouse-home', query: { tab: 'outsourcing' } }" class="outsourcing-link">外包中 {{ outsourcing.length }} 筆</router-link>
    </header>

    <p v-if="status" class="ms-empty" role="status">{{ status }}</p>

    <div v-else class="layout">
      <!-- 左：貨架 -->
      <div class="shelves">
        <nav v-if="shelves.length > 1" class="jump" aria-label="跳到客戶">
          <button v-for="shelf in shelves" :key="shelf.id" type="button" @click="jumpTo(shelf.id)">{{ shelf.name }}</button>
        </nav>

        <div class="shelf-scroll">
          <section v-for="shelf in shelves" :id="`shelf-${shelf.id}`" :key="shelf.id" class="shelf">
            <div class="shelf-head">
              <h2>{{ shelf.name }}</h2>
              <span class="line-label"><span>安全庫存</span></span>
            </div>
            <button v-for="row in shelf.rows" :key="row.key" type="button" class="row" :class="{ 'is-sub': row.isSub, 'is-low': isLow(row.part), 'is-selected': selected?.key === row.key }" :aria-pressed="selected?.key === row.key" @click="openCard(row.key)">
              <span class="name">{{ row.part.name }}<small>{{ row.part.commonName }}</small></span>
              <span class="quantity">{{ format(row.part.quantity) }}</span>
              <span class="gauge" :class="{ 'is-unset': !row.part.safetyStockQuantity }">
                <span v-if="row.part.safetyStockQuantity" class="bar" :style="{ width: barWidth(row.part) }"></span>
              </span>
              <span class="gap">
                <template v-if="row.part.safetyStockQuantity && isLow(row.part)">少 {{ format(row.part.safetyStockQuantity - row.part.quantity) }}</template>
                <template v-else-if="isLow(row.part)">沒有庫存</template>
                <template v-else-if="!row.part.safetyStockQuantity">未設定</template>
                <small v-if="!row.isSub && outsourcedQuantity(row.part)">外包中 {{ format(outsourcedQuantity(row.part)) }}</small>
              </span>
            </button>
          </section>
          <p v-if="!shelves.length" class="ms-empty">找不到部品。試試較短的品番，或關閉「只看不足」。</p>
        </div>
      </div>

      <!-- 右：點了部品是料卡，沒點是「最近進出」和「外包中」 -->
      <aside class="card" :class="{ 'is-open': selected || $route.query.tab }" :aria-label="selected ? '料卡' : '最近進出與外包中'" @keydown.esc="closePanel">
        <template v-if="selected">
          <div class="card-head">
            <div>
              <h2>{{ selected.part.name }}</h2>
              <p>{{ selected.part.commonName }}</p>
            </div>
            <button type="button" class="ms-button ms-button--small" @click="closePanel">關閉</button>
          </div>

          <dl class="figures">
            <div>
              <dt>在庫</dt>
              <dd class="main" :class="{ low: isLow(selected.part) }">{{ format(selected.part.quantity) }}</dd>
            </div>
            <div>
              <dt>安全庫存</dt>
              <dd>{{ selected.part.safetyStockQuantity ? format(selected.part.safetyStockQuantity) : '未設定' }}</dd>
            </div>
            <div v-if="!selected.isSub">
              <dt>外包中</dt>
              <dd>{{ format(outsourcedQuantity(selected.part)) }}</dd>
            </div>
          </dl>

          <div class="moves">
            <button type="button" class="ms-button in" :aria-pressed="move === 'in'" @click="startMove('in')">入庫</button>
            <button type="button" class="ms-button out" :aria-pressed="move === 'out'" @click="startMove('out')">出庫</button>
            <router-link v-if="!selected.isSub" :to="{ name: 'warehouse-outsourcing-list', query: { part: selected.part.name } }" class="ms-button">發外包</router-link>
          </div>

          <form v-if="move" class="move-form" @submit.prevent="submitMove">
            <label class="ms-field">
              <span>日期</span>
              <input v-model="moveDate" type="date" class="ms-input" required>
            </label>
            <label class="ms-field">
              <span>{{ moveLabel }}數量</span>
              <input ref="amountInput" v-model.number="amount" type="number" min="1" class="ms-input" @input="moveError = ''" @keydown.enter.prevent>
            </label>
            <label class="ms-field">
              <span>備註（可空白）</span>
              <input v-model="note" type="text" class="ms-input" @keydown.enter.prevent>
            </label>
            <p v-if="moveError || amountError" class="error" role="alert">{{ moveError || amountError }}</p>
            <dl v-else-if="preview.length" class="preview">
              <div v-for="line in preview" :key="line.name">
                <dt>{{ line.name }}</dt>
                <dd :class="{ low: line.isLow }">{{ format(line.from) }} → {{ format(line.to) }}<small v-if="line.isLow">低於安全庫存</small></dd>
              </div>
            </dl>
            <button type="submit" class="ms-button ms-button--primary" :disabled="isSaving">{{ isSaving ? '存檔中…' : submitLabel }}</button>
          </form>

          <section v-if="!move && selectedOutsourcing.length" class="card-outsourcing" aria-label="外包明細">
            <OutsourcingItems :key="selected.key" :items="selectedOutsourcing" :targets="allRows" @changed="refreshAfterReturn" />
          </section>

          <div v-if="!move" class="period" role="group" aria-label="篩選紀錄日期">
            <input v-model="fromDate" type="date" class="ms-input" aria-label="紀錄開始日">
            <span>到</span>
            <input v-model="toDate" type="date" class="ms-input" aria-label="紀錄結束日">
          </div>
        </template>

        <div v-else class="card-head">
          <div class="ms-tabs" role="tablist" aria-label="切換右側清單">
            <button type="button" role="tab" class="ms-tab" :aria-selected="tab === 'recent'" @click="showTab('recent')">最近進出</button>
            <button type="button" role="tab" class="ms-tab" :aria-selected="tab === 'outsourcing'" @click="showTab('outsourcing')">外包中 {{ outsourcing.length }}</button>
          </div>
          <button type="button" class="ms-button ms-button--small sheet-close" @click="closePanel">關閉</button>
        </div>

        <div v-if="!selected && tab === 'outsourcing'" class="outsourcing-list">
          <OutsourcingItems v-if="outsourcing.length" :items="outsourcing" :targets="allRows" show-part @open="openCard" @changed="refreshAfterReturn" />
          <p v-else class="ms-empty">目前沒有外包中的項目。</p>
          <router-link :to="{ name: 'warehouse-outsourcing-list' }" class="manage-link">新增或刪除外包</router-link>
        </div>

        <div v-else class="card-table">
          <table v-if="records.length" class="ms-table">
            <thead>
              <tr>
                <th scope="col">日期</th>
                <th v-if="!selected" scope="col">品番</th>
                <th scope="col" class="is-number">入庫</th>
                <th scope="col" class="is-number">出庫</th>
                <th scope="col" class="is-number">餘存</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="record in records" :key="record.id">
                <td class="is-nowrap soft">{{ shortDate(record.createdAt) }}</td>
                <th v-if="!selected" scope="row">{{ record.PartNumber?.name || record.SubPartNumber?.name }}</th>
                <td class="is-number in">{{ record.quntityOfWarehousing ? format(record.quntityOfWarehousing) : '' }}</td>
                <td class="is-number out">{{ record.quntityOfShipping ? format(record.quntityOfShipping) : '' }}</td>
                <td class="is-number">{{ format(record.totalQuntity) }}<small v-if="selected && record.note">{{ record.note }}</small></td>
              </tr>
            </tbody>
          </table>
          <p v-else class="ms-empty">{{ emptyRecordsText }}</p>
        </div>
      </aside>
    </div>
  </div>
</template>

<script setup>
import { computed, nextTick, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import partNumbersAPI from '../apis/part_numbers'
import warehouseAPI from '../apis/warehouse'
import { ToastBottom } from '../utils/helpers'
import OutsourcingItems from '../components/OutsourcingItems.vue'

const route = useRoute()
const router = useRouter()

const FULL_RATIO = 3 // 橫條畫滿代表安全庫存的 3 倍，所以安全線固定在 1/3 的位置

const parts = ref([])
const customers = ref([])
const recentRecords = ref([])
const outsourcing = ref([])
const status = ref('載入中…')
const keyword = ref('')
const onlyLow = ref(false)

const selected = ref(null)
const partRecords = ref([])
const recordsStatus = ref('')
const fromDate = ref('')
const toDate = ref('')
const move = ref('')
const amount = ref('')
const note = ref('')
const moveError = ref('')
const moveDate = ref('')
const isSaving = ref(false)
const amountInput = ref(null)

const format = number => Number(number).toLocaleString('en-US')
const pad = number => String(number).padStart(2, '0')
// 轉成日期輸入框用的格式，例如 2026-01-05
const toDateValue = date => `${date.getFullYear()}-${pad(date.getMonth() + 1)}-${pad(date.getDate())}`
// 今年只顯示月/日，其他年份加上年
const shortDate = value => {
  const date = new Date(value)
  const day = `${date.getMonth() + 1}/${date.getDate()}`
  return date.getFullYear() === new Date().getFullYear() ? day : `${pad(date.getFullYear() % 100)}/${day}`
}
// 低於安全庫存，或已經沒有庫存（沒設定安全庫存也算）
const isLow = part => part.quantity < part.safetyStockQuantity || part.quantity <= 0
const barWidth = part => `${Math.min(part.quantity / part.safetyStockQuantity / FULL_RATIO, 1) * 100}%`
const outsourcedQuantity = part => outsourcing.value
  .filter(item => item.PartNumber?.id === part.id)
  .reduce((sum, item) => sum + item.quantity, 0)

// 所有部品和子部品，部品後面接著它的子部品
const allRows = computed(() => parts.value.flatMap(part => [
  { key: `part-${part.id}`, part, isSub: false },
  ...part.subPartNumbers.map(sub => ({ key: `sub-${sub.id}`, part: sub, isSub: true }))
]))
const lowCount = computed(() => allRows.value.filter(row => isLow(row.part)).length)
const selectedOutsourcing = computed(() => {
  if (!selected.value) return []
  const { part, isSub } = selected.value
  return outsourcing.value.filter(item => (isSub ? item.SubPartNumber : item.PartNumber)?.id === part.id)
})

const shelves = computed(() => {
  const text = keyword.value.trim().toLowerCase()
  const matches = part => (!text || `${part.name} ${part.commonName || ''}`.toLowerCase().includes(text)) && (!onlyLow.value || isLow(part))

  return customers.value.map(customer => ({
    id: customer.id,
    name: customer.name,
    rows: parts.value
      .filter(part => (part.customerId ?? part.CustomerId) === customer.id)
      .flatMap(part => {
        const isMatched = matches(part)
        // 部品符合搜尋時連同子部品一起顯示；只看不足時，子部品只留不足的
        const subs = part.subPartNumbers.filter(sub => matches(sub) || (isMatched && !onlyLow.value))
        if (!isMatched && !subs.length) return []
        return [
          { key: `part-${part.id}`, part, isSub: false },
          ...subs.map(sub => ({ key: `sub-${sub.id}`, part: sub, isSub: true }))
        ]
      })
  })).filter(shelf => shelf.rows.length)
})

const records = computed(() => {
  if (!selected.value) return recentRecords.value
  return partRecords.value.filter(record => {
    const day = toDateValue(new Date(record.createdAt))
    return (!fromDate.value || day >= fromDate.value) && (!toDate.value || day <= toDate.value)
  })
})
const emptyRecordsText = computed(() => {
  if (selected.value && recordsStatus.value) return recordsStatus.value
  return selected.value && partRecords.value.length ? '這段期間沒有進出。' : '還沒有進出紀錄。'
})
const moveLabel = computed(() => move.value === 'in' ? '入庫' : '出庫')

const jumpTo = id => {
  document.getElementById(`shelf-${id}`)?.scrollIntoView({
    behavior: window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth'
  })
}

// 右側開著什麼記在網址上（?tab=outsourcing&card=part-1）
// 所以手機的返回鍵會先關料卡、回到原本的分頁，不會離開這頁
const tab = computed(() => route.query.tab === 'outsourcing' ? 'outsourcing' : 'recent')
const showTab = name => router.replace({ name: 'warehouse-home', query: { tab: name } })

const openCard = key => {
  const target = { name: 'warehouse-home', query: { ...route.query, card: key } }
  // 已經開著料卡時用 replace，按一次返回就能關掉，不用一張一張退
  if (selected.value) router.replace(target)
  else router.push(target)
}

// 開著料卡就關料卡；在手機上開著分頁就關分頁
const closePanel = () => {
  const query = selected.value && route.query.tab ? { tab: route.query.tab } : {}
  const target = { name: 'warehouse-home', query }
  if (window.history.state?.back === router.resolve(target).fullPath) router.back()
  else router.replace(target)
}

const showCardFromUrl = () => {
  if (route.name !== 'warehouse-home' || status.value) return
  const key = route.query.card
  if (selected.value?.key === key) return
  const row = allRows.value.find(item => item.key === key)
  if (row) select(row)
  else selected.value = null
}
watch(() => route.query.card, showCardFromUrl)

const select = row => {
  selected.value = row
  move.value = ''
  fromDate.value = ''
  toDate.value = ''
  partRecords.value = []
  recordsStatus.value = '載入中…'
  loadRecords(row)
}

const loadRecords = async row => {
  let found = []
  let message = ''
  try {
    const { data } = await partNumbersAPI.getSearchPartNumbers({ searchText: row.part.name, startDate: '', endDate: '' })
    found = data.warehousingHistories.filter(record => (row.isSub ? record.SubPartNumber : record.PartNumber)?.name === row.part.name)
  } catch (error) {
    message = '無法載入紀錄，請再點一次這個部品。'
  }
  if (selected.value?.key !== row.key) return // 等待期間已經點了別的部品
  partRecords.value = found
  recordsStatus.value = message
}

const startMove = async type => {
  move.value = move.value === type ? '' : type
  amount.value = ''
  note.value = ''
  moveError.value = ''
  moveDate.value = toDateValue(new Date())
  await nextTick()
  amountInput.value?.focus()
}

// 送出前先檢查，回傳要顯示的錯誤；沒問題就回傳空字串
const checkMove = (part, quantity, isIn) => {
  if (!Number.isInteger(quantity) || quantity <= 0) return '請填大於 0 的整數。'
  if (!isIn) return quantity > part.quantity ? `在庫只有 ${format(part.quantity)}，不夠出 ${format(quantity)}。` : ''

  for (const sub of part.subPartNumbers || []) {
    const needed = sub.usagePerUnit * quantity
    if (!(sub.usagePerUnit > 0)) return `子部品 ${sub.name} 還沒設定每單位使用量，請先到「部品」設定。`
    if (sub.quantity < needed) return `子部品 ${sub.name} 只剩 ${format(sub.quantity)}，做 ${format(quantity)} 個需要 ${format(needed)}。`
  }
  return ''
}

// 填數量時就先檢查，並列出存檔後的數量變化
const amountError = computed(() => {
  if (!move.value || amount.value === '' || isSaving.value) return ''
  return checkMove(selected.value.part, Number(amount.value), move.value === 'in')
})
const preview = computed(() => {
  if (!move.value || amount.value === '' || !selected.value) return []
  const { part } = selected.value
  const quantity = Number(amount.value)
  const isIn = move.value === 'in'
  const toLine = (item, change) => {
    const to = item.quantity + change
    return { name: item.name, from: item.quantity, to, isLow: to < item.safetyStockQuantity }
  }
  return [
    toLine(part, isIn ? quantity : -quantity),
    ...(isIn ? part.subPartNumbers || [] : []).map(sub => toLine(sub, -sub.usagePerUnit * quantity))
  ]
})
const submitLabel = computed(() => amount.value === '' || amountError.value ? moveLabel.value : `${moveLabel.value} ${format(amount.value)}`)

const submitMove = async () => {
  if (isSaving.value) return
  const row = selected.value
  const isIn = move.value === 'in'
  const label = moveLabel.value
  const quantity = Number(amount.value)

  moveError.value = checkMove(row.part, quantity, isIn)
  if (moveError.value) return

  const formData = new FormData()
  formData.append(isIn ? 'warehousingList' : 'shipmentList', JSON.stringify([{
    productId: row.part.id,
    isSubPart: row.isSub,
    name: row.part.name,
    date: moveDate.value,
    quantity,
    note: note.value
  }]))

  let message = ''
  isSaving.value = true
  try {
    const { data } = await (isIn ? warehouseAPI.Warehousing : warehouseAPI.Shipping).create(formData)
    // 後端失敗時 HTTP 狀態一樣是 200，所以一定要看 data.status
    if (data.status !== 'success') message = data.message || `${label}沒有存檔，請再試一次。`
  } catch (error) {
    message = `連線中斷，無法確認有沒有存檔。請先看下方紀錄，沒有這筆再重新${label}。`
  }

  // 不論成功或失敗都重新讀取，讓畫面跟資料庫一致
  try {
    await loadStock()
  } catch (error) {
    if (!message) ToastBottom.fire({ icon: 'warning', title: `已${label}，但畫面沒有更新，請重新整理。` })
  }
  isSaving.value = false

  const isStillSelected = selected.value?.key === row.key
  if (isStillSelected) loadRecords(row)
  if (message) {
    if (isStillSelected && move.value) moveError.value = message
    else ToastBottom.fire({ icon: 'error', title: `${row.part.name}：${message}` })
    return
  }
  if (isStillSelected) move.value = ''
  ToastBottom.fire({ icon: 'success', title: `${row.part.name} 已${label} ${format(quantity)}` })
}

const refreshAfterReturn = async returnedId => {
  try {
    await loadStock()
    // 後端刪除外包紀錄可能稍慢，先從畫面拿掉，避免又按一次
    outsourcing.value = outsourcing.value.filter(item => item.id !== returnedId)
  } catch (error) {
    ToastBottom.fire({ icon: 'warning', title: '畫面沒有更新，請重新整理。' })
  }
  if (selected.value) loadRecords(selected.value)
}

const loadStock = async () => {
  const [stock, outsourced] = await Promise.all([partNumbersAPI.getPartNumbers({ customerId: '' }), warehouseAPI.Outsourcinglist.get()])
  parts.value = stock.data.partNumbers
  customers.value = stock.data.customers
  recentRecords.value = stock.data.warehousingHistories
  outsourcing.value = outsourced.data.outsourcinglists || []

  // 料卡換成最新的數量
  if (selected.value) {
    const { isSub, part } = selected.value
    const list = isSub ? parts.value.flatMap(item => item.subPartNumbers) : parts.value
    const latest = list.find(item => item.id === part.id)
    selected.value = latest ? { ...selected.value, part: latest } : null
  }
}

onMounted(async () => {
  try {
    await loadStock()
    status.value = ''
    showCardFromUrl()
  } catch (error) {
    status.value = '無法載入庫存。請確認後端有啟動，再重新整理。'
  }
})
</script>

<style scoped>
.stock {
  --row-columns: minmax(128px, 1.1fr) 68px minmax(90px, 1.4fr) 92px;
  display: flex;
  flex-direction: column;
  gap: 20px;
  height: 100vh;
  height: 100dvh;
  padding: 24px 24px 0;
  color: var(--ms-ink);
  color-scheme: var(--ms-scheme, dark);
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 12px;
}

h1 {
  margin: 0 12px 0 0;
  font-size: 26px;
  font-weight: 600;
}

.search {
  width: 220px;
}

.low-toggle[aria-pressed='true'] {
  border-color: var(--ms-danger);
  background: var(--ms-danger-bg);
  color: var(--ms-danger);
}

.outsourcing-link {
  margin-left: auto;
  color: var(--ms-ink);
  text-decoration: underline;
}

.layout {
  display: grid;
  flex: 1;
  grid-template-columns: minmax(0, 1fr) minmax(320px, 420px);
  gap: 28px;
  min-height: 0;
}

/* ---- 貨架 ---- */
.shelves {
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
}

.jump {
  display: flex;
  flex: none;
  gap: 18px;
  margin-bottom: 8px;
  overflow-x: auto;
  scrollbar-width: none;
}

.jump button {
  padding: 4px 0;
  border: 0;
  background: none;
  color: var(--ms-ink-soft);
  font-size: 15px;
  white-space: nowrap;
}

.jump button:hover {
  color: var(--ms-ink);
  text-decoration: underline;
}

.shelf-scroll {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
}

.shelf {
  padding-bottom: 28px;
}

/* 層板與掛牌，捲動時停在上方 */
.shelf-head {
  position: sticky;
  top: 0;
  z-index: 1;
  display: grid;
  grid-template-columns: var(--row-columns);
  gap: 0 12px;
  height: 40px;
  padding: 0 12px;
  background: linear-gradient(var(--ms-shelf) 4px, var(--ms-surface) 4px);
}

.shelf h2 {
  grid-column: 1 / 3;
  grid-row: 1;
  justify-self: start;
  align-self: start;
  max-width: 100%;
  margin: 3px 0 0;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
  padding: 4px 12px;
  border-radius: 4px;
  background: var(--ms-tag);
  color: var(--ms-tag-ink);
  font-size: 15px;
  font-weight: 600;
}

/* 標在安全線的正上方 */
.line-label {
  position: relative;
  grid-column: 3;
  grid-row: 1;
}

.line-label span {
  position: absolute;
  bottom: 2px;
  left: 33.333%;
  transform: translateX(-50%);
  color: var(--ms-ink-soft);
  font-size: 14px;
  white-space: nowrap;
}

.row {
  display: grid;
  grid-template-columns: var(--row-columns);
  align-items: stretch;
  gap: 0 12px;
  width: 100%;
  margin: 0;
  padding: 0 12px;
  border: 0;
  border-radius: 6px;
  background: none;
  color: var(--ms-ink);
  font-size: 16px;
  text-align: left;
}

.row:hover {
  background: var(--ms-hover);
}

.row.is-selected {
  background: var(--ms-panel);
}

.row > span {
  align-self: center;
}

.name {
  padding: 7px 0;
  font-weight: 600;
  line-height: 1.35;
  overflow-wrap: anywhere;
}

.name small {
  display: block;
  color: var(--ms-ink-soft);
  font-size: 15px;
  font-weight: 400;
}

.is-sub .name {
  padding-left: 20px;
  font-weight: 400;
}

.quantity,
.gap {
  font-variant-numeric: tabular-nums;
  text-align: right;
}

.quantity {
  font-size: 17px;
  font-weight: 600;
}

.gap {
  color: var(--ms-ink-soft);
  font-size: 15px;
  white-space: nowrap;
}

.gap small {
  display: block;
  color: var(--ms-ink-soft);
  font-size: 14px;
}

.is-low .quantity,
.is-low .gap {
  color: var(--ms-danger);
}

/* 橫條：安全線在每一列的同一位置，上下連成一條直線 */
.row > .gauge {
  position: relative;
  display: flex;
  align-items: center;
  align-self: stretch;
}

.gauge::after {
  position: absolute;
  top: 0;
  bottom: 0;
  left: 33.333%;
  width: 2px;
  background: var(--ms-mark);
  content: '';
}

.gauge.is-unset::after {
  background: repeating-linear-gradient(var(--ms-line) 0 4px, transparent 4px 9px);
}

.bar {
  height: 14px;
  border-radius: 0 3px 3px 0;
  background: var(--ms-bar);
}

.is-sub .bar {
  height: 8px;
}

.is-low .bar {
  background: var(--ms-danger-bar);
}

/* ---- 料卡 ---- */
.card {
  position: relative;
  display: flex;
  flex-direction: column;
  gap: 16px;
  min-height: 0;
  margin-bottom: 24px;
  padding: 20px 20px 0;
  border: 0;
  border-radius: 10px;
  background: var(--ms-panel);
}

.card-head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 12px;
}

.card-head h2 {
  margin: 0;
  font-size: 22px;
  font-weight: 600;
  overflow-wrap: anywhere;
}

.card-head p {
  margin: 2px 0 0;
  color: var(--ms-ink-soft);
}

.figures {
  display: flex;
  align-items: flex-end;
  gap: 28px;
  margin: 0;
}

.figures dt {
  color: var(--ms-ink-soft);
  font-size: 14px;
  font-weight: 400;
}

.figures dd {
  margin: 0;
  font-size: 19px;
  font-variant-numeric: tabular-nums;
  line-height: 1.3;
}

.figures .main {
  font-size: 32px;
  font-weight: 600;
  line-height: 1.1;
}

.figures .low,
.error {
  color: var(--ms-danger);
}

.moves {
  display: flex;
  gap: 8px;
}

.moves .ms-button {
  flex: 1;
}

.moves .ms-button:hover {
  background: var(--ms-surface);
}

.moves .ms-button[aria-pressed='true'] {
  border-color: currentColor;
  background: var(--ms-surface);
}

.in {
  color: var(--ms-in);
}

.out {
  color: var(--ms-out);
}

.move-form {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
}

/* 日期和數量並排，其他各佔一整列 */
.move-form > :nth-child(n + 3) {
  grid-column: 1 / -1;
}

.error {
  margin: 0;
}

.preview {
  display: grid;
  gap: 4px;
  max-height: 160px;
  margin: 0;
  overflow-y: auto;
  font-variant-numeric: tabular-nums;
}

.preview div {
  display: flex;
  justify-content: space-between;
  gap: 12px;
}

.preview dt {
  font-weight: 400;
  overflow-wrap: anywhere;
}

.preview dd {
  margin: 0;
  font-weight: 600;
  text-align: right;
}

.preview .low,
.preview .low small {
  color: var(--ms-danger);
}

.preview small {
  display: block;
  font-size: 14px;
}

.period {
  display: flex;
  align-items: center;
  gap: 8px;
  color: var(--ms-ink-soft);
}

.period .ms-input {
  flex: 1;
  min-width: 0;
  height: 36px;
  padding: 0 8px;
  font-size: 14px;
}

.sheet-close {
  display: none;
}

.card-outsourcing {
  flex: none;
  max-height: 45%;
  border-top: 1px solid var(--ms-divider);
  overflow-y: auto;
}

.outsourcing-list {
  flex: 1;
  min-height: 0;
  margin: 0 -20px;
  padding: 0 20px 20px;
  overflow-y: auto;
  overscroll-behavior: contain;
}

.manage-link {
  display: inline-block;
  margin-top: 16px;
  color: var(--ms-ink-soft);
  text-decoration: underline;
}

.manage-link:hover {
  color: var(--ms-ink);
}

.card-table {
  flex: 1;
  min-height: 0;
  margin: 0 -20px;
  padding: 0 8px;
  overflow-y: auto;
  overscroll-behavior: contain;
}

.card-table .ms-table tbody tr:hover > * {
  background: none;
}

.card-table .ms-table td,
.card-table .ms-table th {
  border-color: var(--ms-divider);
}

.card-table small {
  display: block;
  color: var(--ms-ink-soft);
  font-size: 14px;
  white-space: normal;
}

.soft {
  color: var(--ms-ink-soft);
}

.row:focus-visible,
.jump button:focus-visible {
  outline: 3px solid var(--ms-focus);
  outline-offset: -3px;
}

/* 入庫、出庫後，橫條滑到新的長度，看得出變化 */
@media (prefers-reduced-motion: no-preference) {
  .bar {
    transition: width 0.5s ease, background-color 0.5s;
  }
}

@media (max-width: 1240px) {
  .stock {
    --row-columns: minmax(108px, 1.7fr) 60px minmax(56px, 1fr) 82px;
  }

  .layout {
    grid-template-columns: minmax(0, 1fr) 348px;
    gap: 20px;
  }

  .card-table .ms-table th,
  .card-table .ms-table td {
    padding-right: 5px;
    padding-left: 5px;
    font-size: 14px;
  }

  .card-table .ms-table tbody th {
    white-space: nowrap;
  }
}

@media (max-width: 1000px) {
  .layout {
    grid-template-columns: minmax(0, 1fr) 270px;
    gap: 12px;
  }

  /* 視窗很窄時，寧可讓品番斷行，也不要橫向捲動 */
  .card-table .ms-table tbody th {
    white-space: normal;
  }

  .figures {
    gap: 16px;
  }
}

@media (max-width: 900px) {
  .stock {
    --row-columns: minmax(0, 1.8fr) 54px minmax(48px, 1fr) 78px;
    height: auto;
    padding: 16px 12px 32px;
  }

  h1 {
    flex-basis: 100%;
  }

  .search {
    flex: 1;
    width: auto;
    min-width: 0;
  }

  .layout {
    display: block;
  }

  .shelf-scroll {
    overflow: visible;
  }

  .shelf-head {
    top: 56px;
    gap: 0 8px;
    padding: 0 6px;
  }

  .shelf {
    scroll-margin-top: 56px;
  }

  .is-sub .name {
    padding-left: 12px;
  }

  .row {
    gap: 0 8px;
    padding: 0 6px;
  }

  /* 手機：點了部品，料卡從下方蓋上來 */
  .card {
    display: none;
  }

  .sheet-close {
    display: inline-flex;
  }

  .card.is-open {
    position: fixed;
    inset: 72px 0 0;
    z-index: 25;
    display: flex;
    margin: 0;
    border-radius: 16px 16px 0 0;
    box-shadow: 0 0 0 100vh rgb(0 0 0 / 0.55);
  }
}
</style>
