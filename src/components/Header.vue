<template>
  <header class="header">
    <span class="logo">Header</span>
  </header>
</template>

<script>
export default {
  name: "MainHeader"
};
</script>

<style scoped>
.header {
  /* Diubah ke absolute agar tidak ikut saat di-scroll */
  position: absolute; 
  top: 0;
  left: 0;
  right: 0;

  height: 72px;
  padding: 0 40px;
  display: flex;
  align-items: center;

  /* Dibuat transparan agar menyatu dengan background intro di index.vue */
  background: transparent; 
  color: white;

  /* Tetap tinggi agar tidak tertutup elemen lain di awal */
  z-index: 9999; 
}

.logo {
  font-size: 20px;
  font-weight: 600;
  letter-spacing: 2px;
}
</style>