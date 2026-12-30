<template>
  <div class="outsourcing">
    <header class="toolbar">
      <h1>外包清單</h1>
      <button v-show="!isFormOpen" type="button" class="ms-button" @click="isFormOpen = true">快速新增</button>
      <router-link :to="{ name: 'warehouse-outsourcing-new' }" class="ms-button">一次新增多筆</router-link>
    </header>

    <p v-if="status" class="ms-empty" role="status">{{ status }}</p>
    <div v-else class="table-area">
      <OutsourcingListsTable :initial-part-numbers="partNumbers" :initial-part-number-name="partName" :initial-is-show-fast-outsourcing-form-area="isFormOpen" @after-click-toggle-fast-form-area="isFormOpen = false" @after-submited-new="loadPartNumbers" @outsourcing-delete="loadPartNumbers" @outsourcing-is-done-to-submit="loadPartNumbers" />
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import { useRoute } from 'vue-router'
import partNumbersAPI from '../apis/part_numbers'
import OutsourcingListsTable from '../components/OutsourcingListsTable.vue'

const route = useRoute()
const partName = String(route.query.part || '')
const isFormOpen = ref(Boolean(partName))
const partNumbers = ref([])
const status = ref('載入中…')

// 發包、回廠、刪除後都重新讀取，數量檢查才會用到最新的庫存
const loadPartNumbers = async () => {
  try {
    const { data } = await partNumbersAPI.getPartNumbers({ customerId: '' })
    partNumbers.value = data.partNumbers
    status.value = ''
  } catch (error) {
    status.value = '無法載入部品。請確認後端有啟動，再重新整理。'
  }
}

onMounted(loadPartNumbers)
</script>

<style scoped>
.outsourcing {
  padding: 24px;
  color: var(--ms-ink);
}

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
}

h1 {
  margin: 0 auto 0 0;
  font-size: 26px;
  font-weight: 600;
}

.table-area {
  overflow-x: auto;
}

@media (max-width: 900px) {
  .outsourcing {
    padding: 16px;
  }
}
</style>
