<template>
  <AppHeader v-if="mostrarHeader" name="Matheus"/>
  <main>
    <div class="d-flex flex-column gap-1 align-items-center">
      <div>
        <p v-if="mostrarNome">
          {{ primeiroNome }}
          {{ ultimoNome }}
        </p>
      </div>
    
      <div>
        <button v-if="tipoUsuario === 'admin'">Painel Admin</button>
        <button v-else-if="tipoUsuario === 'marketing'">Painel Marketing</button>
        <button v-else>Painel Usuário</button>
      </div>
      
      <div>
        <div v-show="deveMostrarTarefas">
          <div v-for="(tarefa, indice ) in tarefas" v-bind:key="indice">
            <span>{{ indice + 1 }} - {{ tarefa }}</span>
          </div>
        </div>
        <button v-on:click="toggleTarefas">Exibir tarefas</button>
      </div>
    
      <div>
        <button v-on:click="exibirAlert">Exibir alert</button>
        <button v-on:click="exibirAlertComNome('José')">Exibir alert com nome</button>
      </div>
      
      <AppContador/>
    </div>
  </main>

  <AppFooter/>
</template>

<script>
import AppHeader from './components/AppHeader.vue';
import AppFooter from './components/AppFooter.vue';
import AppContador from './components/AppContador.vue';

export default {
  name: "App",
  components: {
    AppHeader,
    AppFooter,
    AppContador,
  },

  methods: {
    exibirAlert() {
      alert("Olá mundo");
    },

    exibirAlertComNome(nome) {
      alert(`Olá ${nome}`);
    },

    toggleTarefas() {
      this.deveMostrarTarefas = !this.deveMostrarTarefas;
    },
  },

  data() {
    return {
      mostrarHeader: true,
      primeiroNome: "Matheus",
      ultimoNome: "Kirst",
      mostrarNome: false,

      tipoUsuario: "admin",

      deveMostrarTarefas: false,
      tarefas: [
        'Estudar mais vue',
        'Revisar django',
        'Descansar e jogar',
        'Pedalar no interior'
      ],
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

.d-flex {
  display: flex;
}

.flex-column {
  flex-direction: column;
}

.gap-1 {
  gap: 1rem;
}

.w-10 {
  width: 10rem;
}

.align-items-center {
  align-items: center;
}
</style>
