<template>
  <div v-show="!isLoading">
    <form v-show="isShowFastOutsourcingFormArea" class="ms-quick-form" aria-label="快速新增外包" @submit.prevent="handleSubmit">
      <div class="ms-quick-form__fields">
        <label class="ms-field">
          <span>發包日</span>
          <input v-model="newOutsourcing.actionDate" type="date" class="ms-input">
        </label>
        <label class="ms-field">
          <span>品番</span>
          <input v-model="newOutsourcing.partNumberName" list="outsourcing-part-list" type="text" class="ms-input">
          <datalist id="outsourcing-part-list">
            <option v-for="partNumber of partNumbers" :key="partNumber.id" :value="partNumber.name"></option>
          </datalist>
        </label>
        <label class="ms-field">
          <span>廠商</span>
          <input v-model="newOutsourcing.partnerFactoryName" list="outsourcing-factory-list" type="text" class="ms-input">
          <datalist id="outsourcing-factory-list">
            <option v-for="partnerFactory of partnerFactories" :key="partnerFactory.id" :value="partnerFactory.name"></option>
          </datalist>
        </label>
        <label class="ms-field">
          <span>製程</span>
          <input v-model="newOutsourcing.productionProcessItemName" list="outsourcing-process-list" type="text" class="ms-input">
          <datalist id="outsourcing-process-list">
            <option v-for="productionProcessItem of productionProcessItems" :key="productionProcessItem.id" :value="productionProcessItem.processName"></option>
          </datalist>
        </label>
        <label class="ms-field">
          <span>數量</span>
          <input v-model="newOutsourcing.quantity" type="number" class="ms-input" min="0">
        </label>
        <label class="ms-field">
          <span>備註（可空白）</span>
          <input v-model="newOutsourcing.note" type="text" class="ms-input">
        </label>
      </div>
      <div class="ms-quick-form__actions">
        <button type="submit" class="ms-button" :disabled="isProcessing">{{ isProcessing ? '處理中…' : '發包' }}</button>
        <button type="button" class="ms-button cancel" @click="toggleShowFastShippingWarehousingFormArea">關閉</button>
      </div>
    </form>

    <table v-if="outsourcinglists.length" class="ms-table">
      <thead>
        <tr>
          <th scope="col">發包日</th>
          <th scope="col">品番</th>
          <th scope="col">廠商／製程</th>
          <th scope="col" class="is-number">數量</th>
          <th scope="col">備註</th>
          <th scope="col">操作</th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="outsourcinglist of outsourcinglists" :key="outsourcinglist.id">
          <td class="is-nowrap soft">{{ outsourcinglist.actionDate }}</td>
          <th scope="row">{{ outsourcinglist.PartNumber?.name || outsourcinglist.SubPartNumber?.name }}</th>
          <td>
            {{ outsourcinglist.PartnerFactory?.name }}
            <div class="soft">{{ outsourcinglist.ProductionProcessItem?.processName }}</div>
          </td>
          <td class="is-number">{{ formatNumber(outsourcinglist.quantity) }}</td>
          <td class="soft">{{ outsourcinglist.note }}</td>
          <td>
            <div class="row-actions">
              <button type="button" class="ms-button ms-button--small" @click="theOutsourcingIsDoneToSubmit(outsourcinglist.id, { partNumberId: outsourcinglist.PartNumber?.id, quantity: outsourcinglist.quantity })">回廠</button>
              <button type="button" class="ms-button ms-button--small ms-button--danger" @click="deleteOutsourcing(outsourcinglist.id, { partNumberName: outsourcinglist.PartNumber?.name, quantity: outsourcinglist.quantity })">刪除</button>
            </div>
          </td>
        </tr>
      </tbody>
    </table>
    <p v-else class="ms-empty">目前沒有外包中的項目。</p>
  </div>
</template>

<script>
/* eslint-disable */
import { ToastBottom, OutsourcingIsDoneToWhere } from '../utils/helpers'
import warehouseAPI from '../apis/warehouse'
import partnerFactoriesAPI from '../apis/partner_factories'
import ProductionProcessItemsAPI from '../apis/production_process_items'

// import Loader from '../components/Loader.vue'
export default {
  props: {
    initialIsShowFastOutsourcingFormArea: {
      type: Boolean
    },
    initialPartNumbers: {
      type: Array
    },
    initialPartNumberName: { // 從料卡按「發外包」過來時，先填好品番
      type: String,
      default: ''
    }
  },
  created() {
    this.newOutsourcing.partNumberName = this.initialPartNumberName
    this.fetchPartNumbers(this.initialPartNumbers)
    this.fetchOutsourcingLists()
    this.fetchPartnerFactories()
    this.fetchProductionProcessItems()
    this.fetchIsShowFastOutsourcingFormArea(this.initialIsShowFastOutsourcingFormArea)
    this.fetchTodaysDate()
    this.isLoading = false
  },
  data() {
    return {
      isLoading: true,
      isShowFastOutsourcingFormArea: false,
      isProcessing: false,
      newOutsourcing: {
        actionDate: '',
        partNumberName: '',
        partnerFactoryName: '',
        productionProcessItemName: '',
        partNumberId: '',
        partnerFactoryId: '',
        productionProcessItemId: '',
        quantity: null,
        note: ''
      },
      outsourcinglists: [],
      partnerFactories: [],
      partNumbers: [],
      productionProcessItems: [],
      subPartNumbers: []
    }
  },
  methods: {
    formatNumber(number) {
      return Number(number).toLocaleString('en-US')
    },
    async fetchOutsourcingLists() {
      try {
        const response = await warehouseAPI.Outsourcinglist.get()
        const { data, status, statusText } = response
        const { outsourcinglists } = data
        if (statusText !== "OK" && status !== 200) { throw new Error() }
        if (data.status !== 'success') { throw new Error(data.message) }
        outsourcinglists.map(outsourcinglist => {
          outsourcinglist.actionDate = `${new Date(outsourcinglist.actionDate).getFullYear()}/${new Date(outsourcinglist.actionDate).getMonth() + 1}/${new Date(outsourcinglist.actionDate).getDate()}`
        })
        this.outsourcinglists = outsourcinglists
      }
      catch (error) {
        ToastBottom.fire({
          icon: "error",
          title: error ? error : "外包清單載入錯誤，請稍後再試。"
        });
        this.isLoading = false
      }
    },
    async fetchPartnerFactories() {
      try {
        const { data, status, statusText } = await partnerFactoriesAPI.getAll()
        const { partnerFactories } = data
        if (statusText !== "OK" && status !== 200) { throw new Error() }
        if (data.status !== 'success') { throw new Error(data.message) }
        this.partnerFactories = partnerFactories
      }
      catch (error) {
        ToastBottom.fire({
          icon: "error",
          title: error ? error : "拿取協力商清單錯誤，請稍後再試。"
        })
      }
    },
    async fetchProductionProcessItems() {
      try {
        const { data, status, statusText } = await ProductionProcessItemsAPI.getAll()
        const { productionProcessItems } = data
        if (statusText !== "OK" && status !== 200) { throw new Error() }
        if (data.status !== 'success') { throw new Error(data.message) }
        this.productionProcessItems = productionProcessItems
      }
      catch (error) {
        ToastBottom.fire({
          icon: "error",
          title: error ? error : "拿取製程項目清單錯誤，請稍後再試。"
        })
      }
    },
    async handleSubmit() {  //新增外包
      try {
        this.isProcessing = true
        const checkPartNumberQuantity = (partNumberName, outsourcingAmount) => { //  檢查數量是否足夠function
          let left = -1, right = this.partNumbers.length
          while (left + 1 !== right) {
            let mid = Math.floor((left + right) / 2)
            if (this.partNumbers[mid].name === partNumberName) {
              if (this.partNumbers[mid].quantity - outsourcingAmount < 0) {
                throw new Error(`"${partNumberName}" 數量不足以發外包`)
              } else {
                return
              }

            } else if (this.partNumbers[mid].name < partNumberName) {
              left = mid
            } else {
              right = mid
            }
          }
          return { result: false, message: '找不到此部品' }
        }
        //
        if (!this.verifyDataAfterSubmit()) { throw new Error('日期、品番號、廠商、製程、數量不可空白') }
        checkPartNumberQuantity(this.newOutsourcing.partNumberName, this.newOutsourcing.quantity) // 呼叫檢查數量是否足夠
        this.fetchAllItemIdAfterSubmit()
        const outsourcingFormData = new FormData()
        outsourcingFormData.append('outsourcinglist', JSON.stringify([this.newOutsourcing]))
        const { data, status, statusText } = await warehouseAPI.Outsourcinglist.create(outsourcingFormData)
        if (status !== 200 && statusText !== 'OK') { throw new Error() }
        if (data.status !== 'success') { throw new Error(data.message) }
        this.outsourcinglists.unshift(this.unshiftOutsourcingDataAfterSubmit(this.newOutsourcing, data.outsourcinglists[0]))
        this.$emit('after-submited-new', data.partNumbers[0], data.warehousingHistories[0], data.outsourcinglists[0].actionDate)
        this.newOutsourcing = { ...this.clearDataAfterSubmit() }
        this.fetchTodaysDate()
        this.isProcessing = false
        ToastBottom.fire({
          icon: "success",
          text: data.message
        })
      } catch (error) {
        this.isProcessing = false
        ToastBottom.fire({
          icon: "error",
          title: error ? error : "拿取製程項目清單錯誤，請稍後再試。"
        })
      }
    },
    verifyDataAfterSubmit() {
      if (
        this.newOutsourcing.actionDate !== '' &&
        this.newOutsourcing.partNumberName !== '' &&
        this.newOutsourcing.partnerFactoryName !== '' &&
        this.newOutsourcing.productionProcessItemName !== '' &&
        Number(this.newOutsourcing.quantity) > 0
      ) {
        return true
      }

      return false
    },
    fetchAllItemIdAfterSubmit() {  //拿取部品ID
      this.partNumbers.map(partNumber => {
        if (partNumber.name === this.newOutsourcing.partNumberName) {
          return this.newOutsourcing.partNumberId = partNumber.id
        }
      })
      this.partnerFactories.map(partnerFactory => {
        if (partnerFactory.name === this.newOutsourcing.partnerFactoryName) {
          return this.newOutsourcing.partnerFactoryId = partnerFactory.id
        }
      })
      this.productionProcessItems.map(productionProcessItem => {
        if (productionProcessItem.processName === this.newOutsourcing.productionProcessItemName) {
          return this.newOutsourcing.productionProcessItemId = productionProcessItem.id
        }
      })
    },
    unshiftOutsourcingDataAfterSubmit(newData, resOutsourcinglists) {
      let outsourcingData = {
        PartNumber: {
          id: newData.partNumberId,
          name: newData.partNumberName
        },
        PartnerFactory: {
          id: newData.partnerFactoryId,
          name: newData.partnerFactoryName
        },
        ProductionProcessItem: {
          id: newData.productionProcessItemId,
          processName: newData.productionProcessItemName
        },
        actionDate: `${new Date(resOutsourcinglists.actionDate).getFullYear()}/${new Date(resOutsourcinglists.actionDate).getMonth() + 1}/${new Date(resOutsourcinglists.actionDate).getDate()}`,
        estimatedReturnDate: null,
        id: resOutsourcinglists.id,
        quantity: Number(newData.quantity)
      }
      return outsourcingData
    },
    clearDataAfterSubmit() {
      let cleanData = {
        actionDate: '',
        partNumberName: '',
        partnerFactoryName: '',
        productionProcessItemName: '',
        partNumberId: '',
        partnerFactoryId: '',
        productionProcessItemId: '',
        quantity: null,
        note: ''
      }
      return cleanData
    },
    async deleteOutsourcing(outsourcinglistId, outsourcingData) {
      try {
        const { data, status, statusText } = await warehouseAPI.Outsourcinglist.delete(outsourcinglistId)
        if (statusText !== "OK" && status !== 200) { throw new Error() }
        if (data.status !== 'success') { throw new Error(data.message) }
        this.$emit('outsourcing-delete', outsourcingData)  //修改頁面(將數量加回去)
        this.outsourcinglists = this.outsourcinglists.filter(outsourcinglist => outsourcinglist.id !== outsourcinglistId)
        ToastBottom.fire({
          icon: "success",
          title: data.message
        })
      }
      catch (error) {
        ToastBottom.fire({
          icon: "error",
          title: error ? error : "拿取製程項目清單錯誤，請稍後再試。"
        })
      }
    },
    async theOutsourcingIsDoneToSubmit(outsourcinglistId, outsourcingData) { // 外包完成回廠
      try {
        const inputBoxPartNumberName = await OutsourcingIsDoneToWhere.fire({  //部品名稱輸入詢問對話框
          inputValidator: (value) => {
            if (!value) { return '請輸入部品番!' }
            const findOnePartNumber = (partNumbers, subPartNumbers, name) => {
              let left = -1, right = partNumbers.length
              while (left + 1 !== right) {  //搜尋是否有這部品
                let mid = Math.floor((left + right) / 2)
                if (partNumbers[mid].name === name) { return true }
                else if (partNumbers[mid].name < name) { left = mid }
                else if (partNumbers[mid].name > name) { right = mid }
              }
              left = -1, right = subPartNumbers.length
              while (left + 1 !== right) {  //搜尋是否有這子部品
                let mid = Math.floor((left + right) / 2)
                if (subPartNumbers[mid].name === name) { return true }
                else if (subPartNumbers[mid].name < name) { left = mid }
                else if (subPartNumbers[mid].name > name) { right = mid }
              }
              return null
            }
            if (!findOnePartNumber(this.partNumbers, this.subPartNumbers, value)) { return '找不到此部品' }
          }
        })
        if (!inputBoxPartNumberName.value) { return }
        const formData = new FormData()
        const fetchPartNumberId = (partNumberName) => { // 拿取部品ID
          let left = -1, right = this.partNumbers.length
          while (left + 1 !== right) { //查找母部品
            let mid = Math.floor((left + right) / 2)
            if (this.partNumbers[mid].name === partNumberName) { return { id: this.partNumbers[mid].id, isSub: false } }
            if (this.partNumbers[mid].name < partNumberName) { left = mid; continue }
            if (this.partNumbers[mid].name > partNumberName) { right = mid; continue }
          }
          left = -1, right = this.subPartNumbers.length
          while (left + 1 !== right) { //查找子部品
            let mid = Math.floor((left + right) / 2)
            if (this.subPartNumbers[mid].name === partNumberName) { return { id: this.subPartNumbers[mid].id, isSub: true } }
            if (this.subPartNumbers[mid].name < partNumberName) { left = mid; continue }
            if (this.subPartNumbers[mid].name > partNumberName) { right = mid; continue }
          }
          return null
        }
        let fetchedPartNumberData = fetchPartNumberId(inputBoxPartNumberName.value)
        outsourcingData.partNumberId = fetchedPartNumberData.id
        outsourcingData.isSub = fetchedPartNumberData.isSub
        outsourcingData.partNumberName = inputBoxPartNumberName.value
        formData.append('partNumberId', JSON.stringify(outsourcingData.partNumberId))
        formData.append('quantity', JSON.stringify(outsourcingData.quantity))
        formData.append('isSub', JSON.stringify(outsourcingData.isSub))
        // 後端會先加庫存、才檢查這筆外包還在不在，所以送出前先確認，避免重複加庫存
        const latest = await warehouseAPI.Outsourcinglist.get()
        if (latest.data.status !== 'success') { throw new Error('連線失敗，還沒有存檔，請再試一次。') }
        if (!latest.data.outsourcinglists.some(item => item.id === outsourcinglistId)) {
          this.outsourcinglists = this.outsourcinglists.filter(item => item.id !== outsourcinglistId)
          ToastBottom.fire({ icon: 'warning', title: '這筆外包已經回廠或刪除，沒有重複加庫存。請重新整理看最新庫存。' })
          return
        }
        const { data, status, statusText } = await warehouseAPI.Outsourcinglist.done(outsourcinglistId, formData)
        if (statusText !== "OK" && status !== 200) { throw new Error() }
        if (data.status !== 'success') { throw new Error(data.message) }
        this.outsourcinglists = this.outsourcinglists.filter(outsourcinglist => outsourcinglist.id !== outsourcinglistId)
        data.warehousingHistory.partNumberName = inputBoxPartNumberName.value
        this.$emit('outsourcing-is-done-to-submit', outsourcingData, data.warehousingHistory)
        ToastBottom.fire({
          icon: "success",
          text: data.message
        })
      }
      catch (error) {
        ToastBottom.fire({
          icon: "error",
          title: error ? error : "拿取製程項目清單錯誤，請稍後再試。"
        })
      }
    },
    fetchPartNumbers(newValue) {
      this.partNumbers = newValue
      // 回廠時用二分搜尋找子部品，所以一定要照品番排序
      this.subPartNumbers = newValue
        .flatMap(partNumber => partNumber.SubPartNumbers || [])
        .sort((a, b) => (a.name < b.name ? -1 : 1))
    },
    fetchIsShowFastOutsourcingFormArea(newValue) {
      this.isShowFastOutsourcingFormArea = newValue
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
      this.newOutsourcing.actionDate = todaysDate
    },
  },
  watch: {
    initialIsShowFastOutsourcingFormArea(newValue) {
      this.fetchIsShowFastOutsourcingFormArea(newValue)
    },
    initialPartNumbers(newValue) {
      this.fetchPartNumbers(newValue)
    }
  },
}
</script>

<style scoped>
.soft {
  color: var(--ms-ink-soft);
}

.row-actions {
  display: flex;
  gap: 8px;
}

.cancel {
  margin-left: auto;
}
</style>
