<template class="flex flex-col justify-center">
  <div>
    <nav class="flex p-4 bg-g6 h-[60px]">
      <div v-for="(item, index) in menuItems" :key="index">
        <router-link :to="item.to" class="nav-link">{{ item.label }}</router-link>
        <span v-if="index < menuItems.length - 1" class="text-g8">|</span>
      </div>
    </nav>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const colors = ['g8', 'light', '#692A90', '#29135D', '#04D1CB', '#6CD2C3', '#ADCD92']

const menuItems = [
  { label: "All", to: "/all" },
  { label: "Forest", to: "/forest" },
  { label: "Wildlife", to: "/wildlife" },
  { label: "Bouquet", to: "/bouquet" },
  { label: "Small", to: "/small" },
  { label: "Wildflowers", to: "/wildflowers" },
  { label: "Smoke", to: "/smoke" },
  { label: "Bubbles", to: "/bubbles" },
]

</script>

<style lang="scss">

.nav-link {
  position: relative;
  text-decoration: none;
  padding: 5px 10px;
}

.nav-link::after {
  content: "";
  position: absolute;
  left: 10px;
  bottom: 2px;
  width: 0%;
  height: 1px;
  background-color: theme('colors.light');
  transition: width 0.3s ease-in-out;
}

.nav-link:hover::after {
  width: calc(100% - 20px);
}
</style>