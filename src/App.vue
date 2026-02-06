<script setup>
  import MainMenu from './components/MainMenu.vue';
</script>

<template>
  <MainMenu></MainMenu>
  <div class="container">
    <router-view></router-view>
  </div>
</template>

<style scoped></style>
