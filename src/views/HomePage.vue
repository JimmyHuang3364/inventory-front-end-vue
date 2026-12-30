<template>
  <div class="home" :class="{ 'is-narrow': isNarrow }">
    <header class="toolbar">
      <h1>庫存總覽</h1>
      <form class="search" @submit.prevent="handleSearchPartNumbers">
        <label class="ms-field search-name">
          <span>品番</span>
          <input v-model="searchText" type="search" class="ms-input" name="searchText" placeholder="輸入部分品番也可以">
        </label>
        <label class="ms-field">
          <span>紀錄開始日</span>
          <input v-model="startDate" type="date" class="ms-input" name="startDate">
        </label>
        <label class="ms-field">
          <span>紀錄結束日</span>
          <input v-model="endDate" type="date" class="ms-input" name="endDate">
        </label>
        <button type="submit" class="ms-button">搜尋</button>
      </form>
    </header>

    <Swiper class="customers" :slides-per-view="'auto'" :space-between="8" :watch-overflow="true">
      <SwiperSlide class="customer-slide">
        <button type="button" class="customer" :aria-pressed="queryCategoryId === ''" @click="func_fetchPartNumbers('')">全部</button>
      </SwiperSlide>
      <SwiperSlide v-for="customer in customers" :key="customer.id" class="customer-slide">
        <button type="button" class="customer" :aria-pressed="queryCategoryId === customer.id" @click="func_fetchPartNumbers(customer.id)">{{ customer.name }}</button>
      </SwiperSlide>
    </Swiper>

    <p v-if="isLoading" class="ms-empty" role="status">載入中…</p>

    <div v-else class="panels">
      <section v-if="!isNarrow" class="panel" aria-labelledby="stock-title">
        <div class="panel-head">
          <h2 id="stock-title">庫存</h2>
          <span v-if="lowStockCount" class="low-count">{{ lowStockCount }} 項庫存不足</span>
        </div>
        <div class="panel-body">
          <PartnumberTable :initialPartNumbers="partNumbers" />
        </div>
      </section>

      <section class="panel">
        <div class="panel-head">
          <div class="ms-tabs" role="tablist" aria-label="切換清單">
            <button v-if="isNarrow" type="button" role="tab" class="ms-tab" :aria-selected="activeTab === 'stock'" @click="activeTab = 'stock'">庫存</button>
            <button type="button" role="tab" class="ms-tab" :aria-selected="activeTab === 'history'" @click="activeTab = 'history'">出入庫紀錄</button>
            <button type="button" role="tab" class="ms-tab" :aria-selected="activeTab === 'outsourcing'" @click="activeTab = 'outsourcing'">外包清單</button>
          </div>
          <span v-if="activeTab === 'stock' && lowStockCount" class="low-count">{{ lowStockCount }} 項庫存不足</span>
          <div v-if="activeTab === 'history'" class="actions">
            <button v-show="!isShowFastShippingWarehousingFormArea" type="button" class="ms-button" @click="isShowFastShippingWarehousingFormArea = true">快速新增</button>
            <router-link :to="{ name: 'warehouse-ShippingWarehousing' }" class="ms-button ms-button--primary">新增出入庫</router-link>
          </div>
          <div v-if="activeTab === 'outsourcing'" class="actions">
            <button v-show="!isShowFastOutsourcingFormArea" type="button" class="ms-button" @click="isShowFastOutsourcingFormArea = true">快速新增</button>
            <router-link :to="{ name: 'warehouse-outsourcing-new' }" class="ms-button ms-button--primary">新增外包</router-link>
          </div>
        </div>
        <div class="panel-body">
          <PartnumberTable v-if="isNarrow" v-show="activeTab === 'stock'" :initialPartNumbers="partNumbers" />
          <WarehousingHistoriesTable v-show="activeTab === 'history'" @after-click-toggle-fast-form-area="() => isShowFastShippingWarehousingFormArea = false" :initial-warehousing-histories="warehousingHistories" :initial-part-numbers="partNumbers" :initial-is-show-fast-shipping-warehousing-form-area="isShowFastShippingWarehousingFormArea" />
          <OutsourcingListsTable v-show="activeTab === 'outsourcing'" @outsourcing-delete="func_afterOutsourcingDoneToUpdateQuantity" @outsourcing-is-done-to-submit="func_afterOutsourcingDoneToUpdateQuantity" @after-submited-new="func_afterSubmitedNew" @after-click-toggle-fast-form-area="() => isShowFastOutsourcingFormArea = false" :initial-is-show-fast-outsourcing-form-area="isShowFastOutsourcingFormArea" :initial-part-numbers="partNumbers" />
        </div>
      </section>
    </div>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'
import { Swiper, SwiperSlide } from 'swiper/vue'
import 'swiper/swiper-bundle.css'
import { ToastBottom } from '../utils/helpers'
import partNumbersAPI from '../apis/part_numbers'
// import { useRouter } from 'vue-router'
// 組件引入
import PartnumberTable from '../components/PartnumberTable.vue'
import WarehousingHistoriesTable from '../components/WarehousingHistoriesTable.vue'
import OutsourcingListsTable from '../components/OutsourcingListsTable.vue'

// const router = useRouter()
const partNumbers = ref([])
const customers = ref([])
const warehousingHistories = ref([])
const searchText = ref('')
const startDate = ref('')
const endDate = ref('')
const isLoading = ref(true)

// 寬螢幕：庫存固定在左邊，右邊切換清單；窄螢幕：庫存也變成其中一個分頁
const narrowQuery = window.matchMedia('(max-width: 1240px)')
const isNarrow = ref(narrowQuery.matches)
const activeTab = ref(narrowQuery.matches ? 'stock' : 'history')
const func_handleWidthChange = (e) => {
  isNarrow.value = e.matches
  if (!e.matches && activeTab.value === 'stock') activeTab.value = 'history'
}

// 低於安全庫存，或已經沒有庫存
const isLowStock = (part) => part.quantity < part.safetyStockQuantity || part.quantity <= 0
const lowStockCount = computed(() => partNumbers.value
  .flatMap(partNumber => [partNumber, ...(partNumber.subPartNumbers || [])])
  .filter(isLowStock).length)

const isShowFastShippingWarehousingFormArea = ref(false)
const isShowFastOutsourcingFormArea = ref(false)
const queryCategoryId = ref(null)

const func_fetchPartNumbers = async (_customerId) => {
  try {
    if (queryCategoryId.value === _customerId) return
    queryCategoryId.value = _customerId
    isLoading.value = true
    const response = await partNumbersAPI.getPartNumbers({ customerId: _customerId });
    const { data, status, statusText } = response;
    const { partNumbers: _partNumbers, customers: _customers, warehousingHistories: _warehousingHistories } = data;
    if (statusText!== "OK" && status!== 200) {
      throw new Error();
    }
    partNumbers.value = _partNumbers
    customers.value = _customers
    warehousingHistories.value = _warehousingHistories
    searchText.value = ''
    startDate.value = ''
    endDate.value = ''
    isLoading.value = false
  } catch (error) {
    ToastBottom.fire({
      icon: "error",
      title: "載入錯誤，請稍後再試。"
    });
    isLoading.value = false
  }
}

//更新partNumbers數量，更新出入庫紀錄
const func_afterOutsourcingDoneToUpdateQuantity = (_outsourcingData, _warehousingHistory) => {
  //呼叫更新出入庫紀錄
  func_warehousingHistoryUpdate(_warehousingHistory)
  for (let partNumber of partNumbers.value) {
    if (partNumber.name === _outsourcingData.partNumberName) {
      partNumber.quantity = partNumber.quantity + Number(_outsourcingData.quantity)
      return
    } else {
      for (let subPartNumber of partNumber.subPartNumbers || []) {
        if (subPartNumber.name === _outsourcingData.partNumberName) {
          subPartNumber.quantity = subPartNumber.quantity + Number(_outsourcingData.quantity)
          return
        }
      }
    }
  }
}

// 更新出入庫紀錄
const func_warehousingHistoryUpdate = (_warehousingHistory) => {
  if (!_warehousingHistory) return
  // 更新出入庫版面
  warehousingHistories.value.unshift({
    PartNumber: { name: _warehousingHistory.partNumberName },
    note: _warehousingHistory.note,
    quntityOfShipping: null,
    quntityOfWarehousing: _warehousingHistory.quntityOfWarehousing,
    textCreatedAt: `${new Date(_warehousingHistory.updatedAt).getFullYear()}/${new Date(_warehousingHistory.updatedAt).getMonth() + 1}/${new Date(_warehousingHistory.updatedAt).getDate()}`,
    totalQuntity: _warehousingHistory.totalQuntity,
  })
  warehousingHistories.value.pop()
}

const func_afterSubmitedNew = (_partNumber, _warehousingHistory, _actionDate) => {
  let left = -1, right = partNumbers.value.length
  while (left + 1!== right) {
    let mid = Math.floor((left + right) / 2)
    if (partNumbers.value[mid].name === _partNumber.name) {
      partNumbers.value[mid].quantity = _partNumber.quantity
      break
    } else if (partNumbers.value[mid].name < _partNumber.name) {
      left = mid
    } else {
      right = mid
    }
  }
  // 更新出入庫版面
  warehousingHistories.value.unshift({
    PartNumber: { name: _partNumber.name },
    note: _warehousingHistory.note,
    quntityOfShipping: _warehousingHistory.quntityOfShipping,
    quntityOfWarehousing: null,
    textCreatedAt: `${new Date(_actionDate).getFullYear()}/${new Date(_actionDate).getMonth() + 1}/${new Date(_actionDate).getDate()}`,
    totalQuntity: _warehousingHistory.totalQuntity,
  })
  warehousingHistories.value.pop()
}

const handleSearchPartNumbers = async () => {
  try {
    const _queryContent = {
      searchText: searchText.value,
      startDate: startDate.value,
      endDate: endDate.value,
    }
    isLoading.value = true
    queryCategoryId.value = null // 搜尋是跨客戶的，取消客戶選取
    const { data, status, statusText } = await partNumbersAPI.getSearchPartNumbers(_queryContent)
    if (statusText!== "OK" && status!== 200) { throw new Error() }
    const { partNumbers: _partNumbers, warehousingHistories: _warehousingHistories } = data;
    partNumbers.value = _partNumbers
    warehousingHistories.value = _warehousingHistories
    isLoading.value = false
  } catch (error) {
    ToastBottom.fire({
      icon: "error",
      title: "載入錯誤，請稍後再試。"
    });
    isLoading.value = false
  }
}

onMounted(() => {
  narrowQuery.addEventListener('change', func_handleWidthChange)
  func_fetchPartNumbers('')
})

onBeforeUnmount(() => {
  narrowQuery.removeEventListener('change', func_handleWidthChange)
})

</script>

<style scoped>
.home {
  display: flex;
  flex-direction: column;
  gap: 16px;
  height: 100vh;
  height: 100dvh;
  padding: 24px 24px 0;
  color: var(--ms-ink);
  color-scheme: var(--ms-scheme, dark);
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  justify-content: space-between;
  gap: 16px 32px;
}

h1 {
  margin: 0;
  font-size: 26px;
  font-weight: 600;
}

.search {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  gap: 8px;
}

.search-name {
  width: 220px;
}

.customers {
  flex: none;
  width: 100%;
  margin: 0;
}

.customer-slide {
  width: auto;
}

.customer {
  height: 36px;
  padding: 0 14px;
  border: 1px solid var(--ms-divider);
  border-radius: 18px;
  background: transparent;
  color: var(--ms-ink-soft);
  font-size: 15px;
}

.customer:hover {
  border-color: var(--ms-line);
  color: var(--ms-ink);
}

.customer[aria-pressed='true'] {
  border-color: var(--ms-ink);
  background: var(--ms-ink);
  color: var(--ms-surface);
}

.customer:focus-visible {
  outline: 3px solid var(--ms-focus);
  outline-offset: -3px;
}

.panels {
  display: grid;
  flex: 1;
  grid-template-columns: minmax(0, 5fr) minmax(0, 7fr);
  gap: 32px;
  min-height: 0;
}

.panel {
  display: flex;
  flex-direction: column;
  min-width: 0;
  min-height: 0;
}

.panel-head {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 8px 16px;
  min-height: 56px;
  padding-bottom: 8px;
}

h2 {
  margin: 0;
  font-size: 17px;
  font-weight: 500;
}

.low-count {
  color: var(--ms-danger);
  font-size: 15px;
}

.actions {
  display: flex;
  gap: 8px;
}

.panel-body {
  flex: 1;
  min-height: 0;
  overflow: auto;
}

.is-narrow .panels {
  grid-template-columns: minmax(0, 1fr);
}

@media (max-width: 900px) {
  .home {
    height: auto;
    min-height: calc(100vh - 56px);
    padding: 16px 16px 32px;
  }

  .search {
    display: grid;
    grid-template-columns: 1fr 1fr;
    width: 100%;
  }

  .search-name {
    width: auto;
  }

  .search-name,
  .search button {
    grid-column: 1 / -1;
  }

  .panel-body {
    overflow: visible;
    overflow-x: auto;
  }
}
</style>
