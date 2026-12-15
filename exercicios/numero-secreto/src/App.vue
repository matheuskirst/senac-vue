<template>
  <header class="header d-flex justify-content-end">
    <button v-on:click="resetGame" class="btn w-6 h-3">Reiniciar</button>
  </header>
  <h1>Acertos: {{ score }}</h1>

  <p>Selecione um número entre {{ minSecretValue }} e {{ maxSecretValue }}</p>

  <div class="d-flex justify-content-center">
    <div class="d-flex flex-wrap justify-content-center gap-05 w-50">
      <div v-for="value in possibleValues" v-bind:key="value">
        <button v-on:click="setSelectedNumber(value)" class="btn w-6 h-3">{{ value }}</button>
      </div>
    </div>
  </div>
  
  <h2>Selecionado: {{ selectedNumber }}</h2>
  
  <button v-on:click="verifyAnswer" class="btn mt-1 w-10 h-3">Verificar</button>
  
  <!-- binding classes -->
  <!-- https://vuejs.org/guide/essentials/class-and-style.html -->
  <h3 :class="{ 'text-success': currentTries <= 2, 'text-warning': currentTries > 2, 'text-danger': currentTries >= 5 }">Tentativas: {{ currentTries }}/{{ maxTries }}</h3>
</template>

<script>
let minSecretValue = 1;
let maxSecretValue = 10;

let maxTries = 5;

// array com todas opções
let allValues = Array.from({ length: (maxSecretValue + 1) - minSecretValue }, (_, i) => minSecretValue + i);

// https://keploy.io/blog/community/javascript-random-number#generating-random-integers-in-a-javascript
function randomNumber(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

export default {
  name: 'App',
  
  components: {},
  
  methods: {
    setSelectedNumber(number) {
      this.selectedNumber = number;
    },

    verifyAnswer() {
      if (this.currentTries >= this.maxTries) {
        this.resetGame()
        alert("Você errou e atingiu o limite de tentativas!\nJogo reiniciado.");
        return;
      }

      if (this.selectedNumber == this.secretNumber) {
        this.score++;
        this.currentTries = 0;
        this.selectedNumber = "Nenhum";
        this.secretNumber = randomNumber(this.minSecretValue, this.maxSecretValue);
        alert("Parabéns você acertou!");
      } else if (this.selectedNumber < this.secretNumber) {
        this.currentTries++;
        alert(`O número secreto é MAIOR que o selecionado (${this.selectedNumber})`);
      } else if (this.selectedNumber > this.secretNumber) {
        this.currentTries++;
        alert(`O número secreto é MENOR que o selecionado (${this.selectedNumber})`);
      }
    },

    resetGame() {
      this.score = 0;
      this.currentTries = 0;
      this.secretNumber = randomNumber(this.minSecretValue, this.maxSecretValue);
      this.selectedNumber = "Nenhum";
    }
  },

  data() {
    return {
      maxSecretValue: maxSecretValue,
      minSecretValue: minSecretValue,
      possibleValues: allValues,
      
      secretNumber: randomNumber(minSecretValue, maxSecretValue),
      selectedNumber: "Nenhum",
      maxTries: maxTries,
      currentTries: 0,
      score: 0,
    }
  },
}
</script>

<style lang="scss">
* {
  color-scheme: dark;
}

#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

h1,
h2,
h3,
h4,
p {
  color: whitesmoke;
}

button {
  background-color: #292d31;
  font-size: larger;
  cursor: pointer;
}

.header {
  padding-inline: 2rem;
}

.d-flex {
  display: flex;
}

.flex-column {
  flex-direction: column;
}

.flex-wrap {
  flex-wrap: wrap;
  flex-basis: 30%;
}

.justify-content-center {
  justify-content: center;
}

.justify-content-end {
  justify-content: flex-end;
}

// gap
@for $i from 1 through 50 {
  .gap-#{$i} {
    gap: $i * 1rem;
  }
}

// half gap
@for $i from 1 through 50 {
  .gap-0#{$i} {
    gap: $i * 0.1rem;
  }
}

// margin top
@for $i from 1 through 50 {
  .mt-#{$i} {
    margin-top: $i * 1rem;
  }
}

// width
@for $i from 1 through 50 {
  .w-#{$i} {
    width: $i * 1rem;
  }
}

// height
@for $i from 1 through 50 {
  .h-#{$i} {
    height: $i * 1rem;
  }
}

.btn {
  border: none;
  border-radius: 8px;

  &:hover {
    filter: brightness(70%);
  }
}

.align-items-center {
  align-items: center;
}

.align-content-center {
  align-content: center;
}

.text-success {
  color: lime;
}

.text-warning {
  color: yellow;
}

.text-danger {
  color: red;
}
</style>
