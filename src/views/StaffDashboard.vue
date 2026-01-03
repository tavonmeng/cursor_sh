<template>
  <div class="staff-dashboard">
    <div class="dashboard-container">
      <Sidebar class="dashboard-sidebar" />
      
      <div class="dashboard-content">
        <router-view />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import Sidebar from '@/components/Sidebar.vue'
</script>

<style lang="scss" scoped>
.staff-dashboard {
  width: 100%;
  height: 100vh;
  background: #F5F5F7;
}

.dashboard-container {
  display: flex;
  height: 100%;
}

.dashboard-sidebar {
  width: 240px;
  flex-shrink: 0;
}

.dashboard-content {
  flex: 1;
  overflow-y: auto;
}
</style>


