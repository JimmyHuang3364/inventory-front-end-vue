<template>
  <header class="mobile-bar">
    <button type="button" class="menu-button" :aria-expanded="isOpen" aria-controls="side-nav" @click="isOpen = !isOpen">選單</button>
    <span class="mobile-title">明盛企業社</span>
  </header>

  <div v-if="isOpen" class="backdrop" @click="isOpen = false"></div>

  <nav id="side-nav" class="side-nav" :class="{ 'is-open': isOpen }" aria-label="主選單" @keydown.esc="isOpen = false">
    <router-link :to="{ name: 'warehouse-home' }" class="brand">明盛企業社</router-link>

    <div class="groups">
      <section v-for="group in visibleGroups" :key="group.title">
        <h2>{{ group.title }}</h2>
        <router-link v-for="item in group.items" :key="item.path" :to="item.path" class="link" :class="{ 'is-current': isCurrent(item) }" :aria-current="isCurrent(item) ? 'page' : undefined">
          {{ item.label }}
        </router-link>
      </section>
    </div>

    <div class="account">
      <span class="user">{{ currentUser.name }}</span>
      <button type="button" class="ms-button ms-button--small" @click="logout">登出</button>
    </div>
  </nav>
</template>

<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { storeToRefs } from 'pinia'
import { useUserStore } from '../stores/userStore'

interface NavItem {
  label: string
  path: string
  maxLevel?: number // 權限等級在 1 ~ maxLevel 之間才看得到；沒有填代表所有人
  alsoMatch?: string // 其他也算在這個項目底下的網址
}

// 要新增功能（例如出勤、成本）時，在這裡加一個分組即可
const groups: { title: string, items: NavItem[] }[] = [
  {
    title: '倉庫',
    items: [
      { label: '庫存總覽', path: '/warehouse/home' },
      { label: '新增出入庫', path: '/warehouse/ShippingWarehousing' },
      { label: '出入庫歷史', path: '/manager/WarehousingHistories', maxLevel: 2 },
    ]
  },
  {
    title: '外包',
    items: [
      { label: '外包清單', path: '/warehouse/outsourcing/list' },
      { label: '新增外包', path: '/warehouse/outsourcing/new' },
      { label: '協力廠商', path: '/manager/partner_factories', maxLevel: 2 },
      { label: '製程項目', path: '/manager/production_process_items', maxLevel: 2 },
    ]
  },
  {
    title: '基本資料',
    items: [
      { label: '部品', path: '/manager/partnumbers', maxLevel: 2, alsoMatch: '/manager/subpartnumbers' },
      { label: '発注人', path: '/manager/customers', maxLevel: 2 },
    ]
  },
  {
    title: '系統',
    items: [
      { label: '使用者', path: '/manager/users', maxLevel: 1 },
      { label: '變更密碼', path: '/users/change-password' },
    ]
  },
]

const route = useRoute()
const router = useRouter()
const userStore = useUserStore()
const { currentUser } = storeToRefs(userStore)
const isOpen = ref<boolean>(false)

const visibleGroups = computed(() => {
  const level = currentUser.value.permissionLevel
  return groups
    .map(group => ({
      ...group,
      items: group.items.filter(item => !item.maxLevel || (level > 0 && level <= item.maxLevel))
    }))
    .filter(group => group.items.length)
})

const isCurrent = (item: NavItem) => [item.path, item.alsoMatch].some(path => path && (route.path === path || route.path.startsWith(`${path}/`)))

const logout = () => {
  userStore.revokeAuthentication()
  router.push({ name: 'sign-in' })
}

watch(() => route.path, () => {
  isOpen.value = false
})
</script>

<style scoped>
.side-nav {
  position: sticky;
  top: 0;
  display: flex;
  flex-direction: column;
  height: 100vh;
  height: 100dvh;
  padding: 20px 12px 16px;
  background: var(--ms-nav);
  color: var(--ms-ink);
  color-scheme: dark;
}

.brand {
  padding: 0 12px 20px;
  color: var(--ms-ink);
  font-size: 21px;
  font-weight: 600;
  letter-spacing: 0.04em;
  text-decoration: none;
}

.groups {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
}

.groups section {
  margin-bottom: 20px;
}

.groups h2 {
  margin: 0 0 4px;
  padding: 0 12px;
  color: var(--ms-ink-soft);
  font-size: 14px;
  font-weight: 400;
}

.link {
  display: block;
  padding: 8px 12px;
  border-radius: 8px;
  color: var(--ms-ink);
  font-size: 16px;
  text-decoration: none;
}

.link:hover {
  background: var(--ms-surface);
}

.link.is-current {
  background: var(--ms-panel);
  box-shadow: inset 3px 0 0 var(--ms-primary);
  font-weight: 600;
}

.brand:focus-visible,
.link:focus-visible,
.menu-button:focus-visible {
  outline: 3px solid var(--ms-focus);
  outline-offset: -3px;
}

.account {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 16px 4px 0 12px;
  border-top: 1px solid var(--ms-divider);
}

.user {
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.mobile-bar {
  display: none;
}

@media (max-width: 900px) {
  .mobile-bar {
    position: sticky;
    top: 0;
    z-index: 20;
    display: flex;
    align-items: center;
    gap: 12px;
    height: 56px;
    padding: 0 16px;
    background: var(--ms-nav);
    color: var(--ms-ink);
  }

  .menu-button {
    height: 40px;
    padding: 0 14px;
    border: 1px solid var(--ms-line);
    border-radius: 8px;
    background: transparent;
    color: var(--ms-ink);
  }

  .mobile-title {
    font-size: 18px;
    font-weight: 600;
  }

  .backdrop {
    position: fixed;
    inset: 0;
    z-index: 29;
    background: rgb(0 0 0 / 0.55);
  }

  .side-nav {
    position: fixed;
    left: 0;
    z-index: 30;
    width: 248px;
    visibility: hidden;
    transform: translateX(-100%);
    transition: transform 0.2s ease, visibility 0.2s;
  }

  .side-nav.is-open {
    visibility: visible;
    transform: none;
  }
}

@media (prefers-reduced-motion: reduce) {
  .side-nav {
    transition: none;
  }
}
</style>
