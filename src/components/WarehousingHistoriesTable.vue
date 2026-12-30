<template>
  <div v-show="!isLoading">
    <form v-if="isShowFastShippingWarehousingFormArea" class="ms-quick-form" aria-label="快速新增出入庫" @submit.prevent>
      <div class="ms-quick-form__fields">
        <label class="ms-field">
          <span>日期</span>
          <input v-model="newWarehousingOrShipping.date" type="date" class="ms-input">
        </label>
        <label class="ms-field">
          <span>品番</span>
          <input v-model="newWarehousingOrShipping.name" list="history-part-list" type="text" class="ms-input">
          <datalist id="history-part-list">
            <option v-for="item of partNumbersAndSubPartNumbersList" :key="item.name" :value="item.name"></option>
          </datalist>
        </label>
        <label class="ms-field">
          <span>數量</span>
          <input v-model="newWarehousingOrShipping.quantity" type="number" class="ms-input" min="0">
        </label>
        <label class="ms-field">
          <span>備註（可空白）</span>
          <input v-model="newWarehousingOrShipping.note" type="text" class="ms-input">
        </label>
      </div>
      <div class="ms-quick-form__actions">
        <button type="button" class="ms-button in" :disabled="isProcessing" @click="handleSubmitWarehousing">入庫</button>
        <button type="button" class="ms-button out" :disabled="isProcessing" @click="handleSubmitShipping">出庫</button>
        <button type="button" class="ms-button cancel" @click="toggleShowFastShippingWarehousingFormArea">關閉</button>
      </div>
    </form>

    <table v-if="warehousingHistories.length" class="ms-table">
      <thead>
        <tr>
          <th scope="col">日期</th>
          <th scope="col">品番</th>
          <th scope="col" class="is-number">入庫</th>
          <th scope="col" class="is-number">出庫</th>
          <th scope="col" class="is-number">餘存</th>
          <th scope="col">備註</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="(history, index) in warehousingHistories" :key="history.id || `new-${index}`">
          <td class="is-nowrap soft">{{ history.textCreatedAt }}</td>
          <th scope="row">{{ history.PartNumber?.name || history.SubPartNumber?.name }}</th>
          <td class="is-number in">{{ formatNumber(history.quntityOfWarehousing) }}</td>
          <td class="is-number out">{{ formatNumber(history.quntityOfShipping) }}</td>
          <td class="is-number">{{ formatNumber(history.totalQuntity) }}</td>
          <td class="soft">{{ history.note }}</td>
        </tr>
      </tbody>
    </table>
    <p v-else class="ms-empty">沒有符合條件的出入庫紀錄。</p>
  </div>
</template>

<script>
import { ToastBottom } from '../utils/helpers'
import partNumbersAPI from '../apis/part_numbers'
import warehouseAPI from '../apis/warehouse'

export default {
  inject: ['reload'],
  props: {
    initialWarehousingHistories: {
      type: Array,
    },
    initialIsShowFastShippingWarehousingFormArea: {
      type: Boolean
    },
    initialPartNumbers: {
      type: Array
    }
  },
  created() {
    this.fetchInitialWarehousingHistories(this.initialWarehousingHistories);
    this.fetchIsShowFastShippingWarehousingFormArea(this.initialIsShowFastShippingWarehousingFormArea)
    this.fetchInitialPartNumbers(this.initialPartNumbers)
    this.fetchSubPartNumbers()
    this.fetchTodaysDate()
    // this.mergePartNumbersAndSubPartNumbersToList() 這邊呼叫無變化，故從 this.fetchSubPartNumbers() 裡面呼叫。
    this.isLoading = false
  },
  data() {
    return {
      newWarehousingOrShipping: {
        date: '',
        name: '',
        quantity: null,
        note: '',
        productId: '',
        isSubPart: false
      },
      partNumbersList: [],
      subPartNumbersList: [],
      partNumbersAndSubPartNumbersList: [],
      warehousingHistories: [],
      shipmentList: [],
      warehousingList: [],
      isLoading: true,
      isProcessing: false,
      isShowFastShippingWarehousingFormArea: false
    }
  },
  methods: {
    formatNumber(number) {
      return number === null || number === undefined ? '' : Number(number).toLocaleString('en-US')
    },
    fetchInitialWarehousingHistories(newValue) {
      this.warehousingHistories = newValue
    },
    fetchIsShowFastShippingWarehousingFormArea(newValue) {
      this.isShowFastShippingWarehousingFormArea = newValue
    },
    fetchInitialPartNumbers(newValue) {
      this.partNumbersList = newValue
    },
    async fetchSubPartNumbers() {
      try {
        const { data, status, statusText } = await partNumbersAPI.getSubPartNumbers()
        if (statusText !== 'OK' && status !== 200) { throw new Error() }
        const { subPartNumbers } = data
        this.subPartNumbersList = subPartNumbers
        this.mergePartNumbersAndSubPartNumbersToList() // 從created呼叫無變化，所以從這邊呼叫
      } catch (error) {
        ToastBottom.fire({
          icon: 'error',
          title: '載入資料錯誤，請稍後在試。'
        })
      }
    },
    mergePartNumbersAndSubPartNumbersToList() {  // 合併partNumbersList & subPartNumbersList 至 partNumbersAndSubPartNumbersList 給 品番號 option element 使用
      this.partNumbersAndSubPartNumbersList = this.partNumbersList.concat(this.subPartNumbersList)
    },
    async handleSubmitWarehousing() {
      if (this.isProcessing) return
      this.isProcessing = true
      try {
        if (!this.verifyDataAfterSubmit()) { throw new Error('日期、品番號、數量不可空白') } // 驗證資料完整性
        const item = this.fetchPartNumberIdOrSubPartNumberId()
        if (!item) { throw new Error('找不到這個品番') }
        this.warehousingList = [item] // 用取代的，失敗後重送才不會記兩次
        const WarehousingFormData = new FormData()
        WarehousingFormData.append('warehousingList', JSON.stringify(this.warehousingList))
        const { data } = await warehouseAPI.Warehousing.create(WarehousingFormData)
        const WarehousingDataStatus = data.status
        const WarehousingDataMessage = data.message
        if (WarehousingDataStatus !== 'success') { throw new Error(WarehousingDataMessage ? WarehousingDataMessage : `入庫時發生錯誤，請稍後在試。`) }
        this.warehousingList = []
        ToastBottom.fire({
          icon: 'success',
          title: `入庫資料登載成功`
        })
        this.reload();
      }
      catch (error) {
        ToastBottom.fire({
          icon: "error",
          title: error ? error : "存檔失敗，請稍後再試。"
        })
      } finally {
        this.isProcessing = false
      }
    },
    async handleSubmitShipping() {
      if (this.isProcessing) return
      this.isProcessing = true
      try {
        if (!this.verifyDataAfterSubmit()) { throw new Error('日期、品番號、數量不可空白') } // 驗證資料完整性
        const item = this.fetchPartNumberIdOrSubPartNumberId()
        if (!item) { throw new Error('找不到這個品番') }
        if (!this.checkPartOrSubPartQuantityToShip()) { throw new Error('數量不足以出貨，請檢查在庫量。') }
        this.shipmentList = [item] // 用取代的，失敗後重送才不會記兩次
        const shippingFormData = new FormData()
        shippingFormData.append('shipmentList', JSON.stringify(this.shipmentList))
        const { data } = await warehouseAPI.Shipping.create(shippingFormData)
        const shippingDataStatus = data.status
        const shippingDataMessage = data.message
        if (shippingDataStatus !== 'success') { throw new Error(shippingDataMessage ? shippingDataMessage : `出貨時發生錯誤，請稍後在試。`) }
        this.shipmentList = []
        ToastBottom.fire({
          icon: 'success',
          title: `出庫資料登載成功`
        })
        this.reload();
      }
      catch (error) {
        ToastBottom.fire({
          icon: "error",
          title: error ? error : "存檔失敗，請稍後再試。"
        })
      } finally {
        this.isProcessing = false
      }
    },
    verifyDataAfterSubmit() {  // 驗證資料完整性
      if (
        this.newWarehousingOrShipping.date !== '' &&
        this.newWarehousingOrShipping.name !== '' &&
        Number(this.newWarehousingOrShipping.quantity) > 0
      ) {
        return true
      }
    },
    fetchPartNumberIdOrSubPartNumberId() {
      try {
        for (let partNumber of this.partNumbersList) {
          if (partNumber.name === this.newWarehousingOrShipping.name) {
            this.newWarehousingOrShipping.productId = partNumber.id
            this.newWarehousingOrShipping.isSubPart = false
            return this.newWarehousingOrShipping
          }
        }

        for (let subPartNumber of this.subPartNumbersList) {
          if (subPartNumber.name === this.newWarehousingOrShipping.name) {
            this.newWarehousingOrShipping.productId = subPartNumber.id
            this.newWarehousingOrShipping.isSubPart = true
            return this.newWarehousingOrShipping
          }
        }
      }
      catch (error) {
        ToastBottom.fire({
          icon: "error",
          title: "取得不品ID時出現錯誤。"
        })
      }
    },
    checkPartOrSubPartQuantityToShip() {
      for (let partNumber of this.partNumbersList) {
        if (partNumber.name === this.newWarehousingOrShipping.name) {
          if ((partNumber.quantity - Number(this.newWarehousingOrShipping.quantity)) >= 0) {
            return true
          } else {
            return false
          }
        }
      }

      for (let subPartNumber of this.subPartNumbersList) {
        if (subPartNumber.name === this.newWarehousingOrShipping.name) {
          if ((subPartNumber.quantity - Number(this.newWarehousingOrShipping.quantity)) >= 0) {
            return true
          } else {
            return false
          }
        }
      }
    },
    toggleShowFastShippingWarehousingFormArea() {
      this.$emit('after-click-toggle-fast-form-area')
    },
    fetchTodaysDate() {
      let thisYear = (new Date().getFullYear()).toString()
      let thisMonth = ''
      let thisDate = ''

      if (new Date().getMonth() < 9) { thisMonth = `0${(new Date().getMonth() + 1).toString()}` } else { thisMonth = (new Date().getMonth() + 1).toString() }
      if (new Date().getDate() < 10) { thisDate = `0${new Date().getDate().toString()}` } else { thisDate = new Date().getDate().toString() }

      const todaysDate = `${thisYear}-${thisMonth}-${thisDate}`
      this.newWarehousingOrShipping.date = todaysDate
    },
  },
  watch: {
    initialWarehousingHistories(newValue) {
      this.fetchInitialWarehousingHistories(newValue)
    },
    initialIsShowFastShippingWarehousingFormArea(newValue) {
      this.fetchIsShowFastShippingWarehousingFormArea(newValue)
    },
    initialPartNumbers(newValue) {
      this.fetchInitialPartNumbers(newValue)
    }
  },
}
</script>

<style scoped>
.soft {
  color: var(--ms-ink-soft);
}

.in {
  color: var(--ms-in);
}

.out {
  color: var(--ms-out);
}

.cancel {
  margin-left: auto;
}
</style>
