<template>
  <AppHeader v-if="mostrarHeader" :name='primeiroNome'/>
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
        <button v-on:click="toggleTarefas">Exibir tarefas</button>
        <div v-show="deveMostrarTarefas">
          <ItemTarefa v-for="(tarefa, indice) in tarefas" v-bind:key="indice" :indice="indice" :tarefa="tarefa"></ItemTarefa>
        </div>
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
import ItemTarefa from './components/ItemTarefa.vue';

export default {
  name: "App",
  components: {
    AppHeader,
    AppFooter,
    AppContador,
    ItemTarefa,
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
        {
          id: 1,
          titulo: 'Estudar mais vue',
          descricao: 'Focar durante as férias',
          imgUrl: '',
          completado: false
        },
        {
          id: 2,
          titulo: 'Revisar django',
          descricao: 'djanho',
          imgUrl: '',
          completado: false
        },
        {
          id: 3,
          titulo: 'Ir pra praia',
          descricao: 'Ver caminho e hospedagem',
          imgUrl: '',
          completado: true
        },
        {
          id: 4,
          titulo: 'Jogar GTA 6',
          descricao: 'Thank you cyberleek',
          imgUrl: '',
          completado: false
        },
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
