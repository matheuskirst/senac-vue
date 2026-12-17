<template>
  <h1 class="title">TREPANG²</h1>
  <h2 class="subtitle">BREAK THE CYCLE</h2>
  <h2 class="undertitle">CHOOSE YOUR FIGHTER</h2>
  <div class="container">
    <div class="container-secondary">
      <CharacterCard v-if="firstCharacter" :character="firstCharacter" @remove="() => firstCharacter = null"/>
    </div>
    
    <div class="container-secondary">
      <CharacterList :characters="characters"/>
    </div>
    
    <div class="container-secondary">
      <CharacterCard v-if="secondCharacter" :character="secondCharacter" @remove="() => secondCharacter = null"/>
    </div>
  </div>
</template>

<script setup>
import { ref, provide } from 'vue';

import charactersJson from './assets/characters.json';

import CharacterCard from './components/CharacterCard.vue';
import CharacterList from './components/CharacterList.vue';

const characters = ref(charactersJson);

let firstCharacter = ref(null);
let secondCharacter = ref(null);

function selectCharacter(character) {
  if (firstCharacter.value == character) {
    return;
  }
  
  if (!firstCharacter.value) {
    firstCharacter.value = character;
  } else if (firstCharacter.value && !secondCharacter.value) {
    secondCharacter.value = character;
  }
}

provide('firstCharacter', firstCharacter)
provide('secondCharacter', secondCharacter)
provide('selectCharacter', selectCharacter);
</script>

<style scoped>
.title {
  font-family: pirulen;
  transform: scale(1, 1.2);
  margin-bottom: 0;
  color: white;
}

.subtitle {
  margin-top: 10px;
  margin-bottom: 2rem;
  text-decoration-line: line-through;
}

.undertitle {
  font-family: industry_black;
  color: white;
}
</style>

<style>
@font-face {
  font-family: industry_black;
  src: url('@/assets/fonts/IndustryTest-Black.otf');
}

@font-face {
  font-family: pirulen;
  src: url('@/assets/fonts/Pirulen-Rg.otf');
}

html,
body {
  height: 100vh;
  margin: 0;
}

body {
  display: flex;
  flex-direction: column;
}

#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;

  color-scheme: dark;
  background-color: #161d24;

  flex-grow: 1;
}

.container {
  display: flex;
  flex-direction: row;
}

.container-secondary {
  display: flex;
  flex: 1;
  justify-content: center;
}

.flex-wrap {
  flex-wrap: wrap;
  flex-basis: 50%;
}
</style>
