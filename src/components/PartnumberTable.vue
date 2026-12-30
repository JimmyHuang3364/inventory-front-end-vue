<template>
  <table v-if="partNumbers.length" class="ms-table">
    <thead>
      <tr>
        <th scope="col">品番</th>
        <th scope="col" class="note-column">備註</th>
        <th scope="col" class="is-number">在庫</th>
        <th scope="col" class="is-number">安全庫存</th>
      </tr>
    </thead>
    <tbody>
      <tr v-for="row in rows" :key="row.key" :class="{ 'is-sub': row.isSub, 'is-low': row.isLow }">
        <th scope="row" class="name">
          {{ row.name }}
          <small>{{ row.commonName }}</small>
        </th>
        <td class="note note-column">{{ row.commonName }}</td>
        <td class="is-number quantity">
          <span>{{ formatNumber(row.quantity) }}</span>
          <small v-if="row.isLow">{{ row.safetyStockQuantity ? `少 ${formatNumber(row.safetyStockQuantity - row.quantity)}` : '沒有庫存' }}</small>
        </td>
        <td class="is-number note">{{ row.safetyStockQuantity ? formatNumber(row.safetyStockQuantity) : '未設定' }}</td>
      </tr>
    </tbody>
  </table>
  <p v-else class="ms-empty">找不到部品。試試較短的品番，或選「全部」。</p>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  initialPartNumbers: {
    type: Array,
    default: () => []
  }
})

const partNumbers = computed(() => props.initialPartNumbers)

// 攤平成一列一列：部品後面接著它的子部品
const rows = computed(() => partNumbers.value.flatMap(partNumber => {
  // 搜尋結果可能直接就是子部品，這時會帶有所屬部品的 id
  const isSub = Boolean(partNumber.PartNumberId || partNumber.partNumberId)
  return [
    toRow(partNumber, isSub),
    ...(partNumber.subPartNumbers || []).map(subPartNumber => toRow(subPartNumber, true))
  ]
}))

const toRow = (part, isSub) => ({
  key: `${isSub ? 'sub' : 'part'}-${part.id}`,
  name: part.name,
  commonName: part.commonName,
  quantity: part.quantity,
  safetyStockQuantity: part.safetyStockQuantity,
  isSub,
  isLow: part.quantity < part.safetyStockQuantity || part.quantity <= 0
})

const formatNumber = number => Number(number).toLocaleString('en-US')
</script>

<style scoped>
.name {
  overflow-wrap: anywhere;
}

.name small {
  display: none;
  color: var(--ms-ink-soft);
  font-size: 14px;
  font-weight: 400;
}

.note {
  color: var(--ms-ink-soft);
}

.quantity {
  font-size: 16px;
  font-weight: 600;
}

.quantity small {
  display: block;
  font-size: 13px;
  font-weight: 400;
}

/* 子部品：縮排、字體較輕 */
.is-sub .name {
  padding-left: 32px;
  font-weight: 400;
}

.is-sub .quantity {
  font-weight: 400;
}

/* 紅色只用在庫存不足 */
.ms-table .is-low .quantity {
  background: var(--ms-danger-bg);
  color: var(--ms-danger);
  font-weight: 600;
}

/* 手機：備註移到品番下方，讓品番有空間不斷行 */
@media (max-width: 600px) {
  .note-column {
    display: none;
  }

  .name small {
    display: block;
  }
}
</style>
