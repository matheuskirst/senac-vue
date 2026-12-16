<template>
  <div>
    <p>Contador: {{ contagem }}</p>
    
    <div class="d-flex gap-05">
      <AppButton v-on:click="CounterAdd" :text="'Adicionar'"/>
      <AppButton v-on:click="CounterSub" :text="'Remover'"/>
      <AppButton v-on:click="CounterReset" :text="'Reiniciar'"/>
    </div>
  </div>
</template>

<script>
import AppButton from './AppButton.vue';

export default {
  name: "AppContador",

  components: {
    AppButton
  },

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
