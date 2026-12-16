<template>
  <header class="header">
    <h1>Olá {{ name }}!</h1>
  </header>
</template>

<script>
export default {
  name: "AppHeader",
  props: {
    name: String
  }
}
</script>

<style scoped>
h1 {
  color: #ffffff;
  font-size: 40px;
  margin-top: 1rem;
}

.header {
  display: flex;
  gap: 1rem;
  padding-inline: 1rem;
  height: 80px;
  background-color: #000000;
}
</style>
