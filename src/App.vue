<template>
  <div :class="{ 'app-shell': showSideNav }">
    <SideNav v-if="showSideNav" />
    <TopNavbar v-else-if="$route.name && $route.name !== 'sign-in'" />
    <div class="app-content">
      <router-view v-if="isRouterAlive" />
    </div>
  </div>
</template>

<script>
import 'bootstrap'
import 'bootstrap/dist/css/bootstrap.min.css'
import { mapState } from 'pinia'
import { useUserStore } from './stores/userStore'
import SideNav from './components/SideNav.vue';
import TopNavbar from './components/TopNavbar.vue';
export default {
  name: "App",
  components: { SideNav, TopNavbar },
  computed: {
    ...mapState(useUserStore, ['isAuthenticated']),
    showSideNav() {
      return this.isAuthenticated && !!this.$route.name && this.$route.name !== 'sign-in'
    }
  },
  provide() {
    return {
      reload: this.reload
    }
  },

  data() {
    return {
      isRouterAlive: true
    }
  },

  methods: {
    reload() {
      this.isRouterAlive = false;
      this.$nextTick(function () {
        this.isRouterAlive = true;
      });
    }
  },
}
</script>

<style scoped>
.app-shell {
  display: grid;
  grid-template-columns: 208px minmax(0, 1fr);
  min-height: 100vh;
  background: var(--ms-surface);
  font-family: var(--ms-font);
}

.app-content {
  min-width: 0;
}

@media (max-width: 900px) {
  .app-shell {
    display: block;
  }
}
</style>
