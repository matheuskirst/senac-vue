<template>
  <div>
    <p>Contador: {{ contagem }}</p>
    
    <button v-on:click="CounterAdd">Adicionar</button>
    <button v-on:click="CounterSub">Remover</button>
    <button v-on:click="CounterReset">Reiniciar</button>
  </div>
</template>

<script>
export default {
  name: "AppContador",

  methods: {
    CounterAdd() {
      this.contagem++;
    },

    CounterSub() {
      this.contagem--;
    },

    CounterReset() {
      this.contagem = 0;
    },
  },

  data() {
    return {
      contagem: 0,
    }
  }
}
</script>

<style scoped>

</style>
