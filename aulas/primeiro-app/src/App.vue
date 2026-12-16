<template>
  <AppHeader v-if="mostrarHeader" :name='primeiroNome'/>
  <main class="mb-1">
    <div class="d-flex flex-column gap-1 align-items-center">
      <div>
        <p v-if="mostrarNome">
          {{ primeiroNome }}
          {{ ultimoNome }}
        </p>
      </div>

      
      <div>
        <AppButton v-if="tipoUsuario === 'admin'" :text="'Painel Admin'"/>
        <AppButton v-else-if="tipoUsuario === 'marketing'" :text="'Painel Marketing'"/>
        <AppButton v-else :text="'Painel Usuário'"/>
      </div>
      
      <div>
        <AppButton v-on:click="toggleTarefas" :text="'Exibir Tarefas'"/>
        <div v-show="deveMostrarTarefas">
          <ItemTarefa v-for="(tarefa) in tarefas" v-bind:key="tarefa.id" :tarefa="tarefa"></ItemTarefa>
        </div>
      </div>
      
      <div class="d-flex gap-05">
        <AppButton v-on:click="exibirAlert" :text="'Exibir alert'"/>
        <AppButton v-on:click="exibirAlertComNome('José')" :text="'Exibir alert com nome'"/>
      </div>
      
      <AppContador/>
    </div>
  </main>

  <AppFooter/>
</template>

<script>
import AppHeader from './components/AppHeader.vue';
import AppFooter from './components/AppFooter.vue';
import AppButton from './components/AppButton.vue';
import AppContador from './components/AppContador.vue';
import ItemTarefa from './components/ItemTarefa.vue';

export default {
  name: "App",
  components: {
    AppHeader,
    AppFooter,
    AppButton,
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

      deveMostrarTarefas: true,
      tarefas: [
        {
          id: 1,
          titulo: 'Estudar mais vue',
          descricao: 'Focar durante as férias',
          imgUrl: 'https://thumb.wikimedia.org/wikipedia/commons/thumb/9/95/Vue.js_Logo_2.svg/3840px-Vue.js_Logo_2.svg.png?utm_source=commons.wikimedia.org&utm_campaign=index&utm_content=thumbnail',
          completado: false
        },
        {
          id: 2,
          titulo: 'Revisar django',
          descricao: 'djanho',
          imgUrl: 'https://assets.streamlinehq.com/image/private/w_300,h_300,ar_1/f_auto/v1/icons/3/django-icon-ozb2brnujb9dunjyx3d9xe.png/django-icon-p0v5p3t0ixxd5d03b6zt.png',
          completado: false
        },
        {
          id: 3,
          titulo: 'Ir pra praia',
          descricao: 'Ver caminho e hospedagem',
          imgUrl: 'https://dynamic-media-cdn.tripadvisor.com/media/photo-o/15/17/7f/a5/big-beach.jpg?w=1200&h=-1&s=1',
          completado: true
        },
        {
          id: 4,
          titulo: 'Jogar GTA 6',
          descricao: 'Thank you cyberleek',
          imgUrl: 'https://thumb.wikimedia.org/wikipedia/commons/thumb/d/d6/Grand_Theft_Auto_VI_logo_%28with_gradient%29.svg/3840px-Grand_Theft_Auto_VI_logo_%28with_gradient%29.svg.png?utm_source=pt.wikipedia.org&utm_campaign=index&utm_content=thumbnail',
          completado: false
        },
      ],
    }
  }
}
</script>

<style>
body {
  margin: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
}

h1 {
  margin-top: 0;
}

#app {
  font-family: Avenir, Arial, Helvetica, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: white;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
  background-color: #151d24;
  text-align: center;
}


.d-flex {
  display: flex;
}

.flex-column {
  flex-direction: column;
}

.gap-05 {
  gap: 0.5rem;
}

.gap-1 {
  gap: 1rem;
}

.w-10 {
  width: 10rem;
}

.mb-1 {
  margin-bottom: 1rem;
}

.align-items-center {
  align-items: center;
}
</style>
