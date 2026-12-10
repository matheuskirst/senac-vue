<template>
  <AppHeader v-if="mostrarHeader"/>
  <p v-if="mostrarNome">
    {{ primeiroNome }}
    {{ ultimoNome }}
  </p>

  <button v-if="tipoUsuario === 'admin'">Painel Admin</button>
  <button v-else-if="tipoUsuario === 'marketing'">Painel Marketing</button>
  <button v-else>Painel Usuário</button>
  <AppFooter/>
</template>

<script>
import AppHeader from './components/AppHeader.vue';
import AppFooter from './components/AppFooter.vue';

export default {
  name: "App",
  components: {
    AppHeader,
    AppFooter,
  },
  data() {
    return {
      mostrarHeader: true,
      primeiroNome: "Matheus",
      ultimoNome: "Kirst",
      mostrarNome: false,

      tipoUsuario: "marketing",
    }
  }
}
</script>

<style>
#app {
  font-family: Avenir, Arial, Helvetica, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
