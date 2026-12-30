<template>
  <!-- 未登入時的頁面（個人練習作品等）使用；登入後改用 SideNav -->
  <nav class="navbar navbar-dark" style="background-color: rgb(36, 36, 36);">
    <router-link :to="{ name: isPractisePage ? 'personalPractise' : 'warehouse-home' }" class="navbar-brand" style="font-weight: bold;">
      <h2>{{ isPractisePage ? '個人練習作品' : '明盛企業社' }}</h2>
    </router-link>
  </nav>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const isPractisePage = computed(() => /personalpractise/i.test(route.path))
</script>
