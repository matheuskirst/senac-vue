<template>
  <img class="background-image" src="https://static.wikia.nocookie.net/trepang2/images/f/f5/MM_Prologue_1.png/revision/latest?cb=20240228114230" alt="level image">

  <header class="header">
    <div class="title-container">
      <h1 class="title">TREPANG²</h1>
      <h2 class="subtitle">BREAK THE CYCLE</h2>
    </div>

    <!-- <div class="levels-container">
      <label for="levels">Missões</label>
      <select name="levels" id="levels-select">
      </select>
    </div> -->
  </header>

  <div class="content">
    <h1 class="undertitle">CHOOSE YOUR FIGHTER</h1>
    <div class="container">
      <div class="container-secondary">
        <CharacterCard v-if="firstCharacter" :character="firstCharacter" @remove="removeFirst"/>
      </div>
      
      <div class="container-secondary">
        <CharacterList :characters="characters"/>
      </div>
      
      <div class="container-secondary">
        <CharacterCard v-if="secondCharacter" :character="secondCharacter" @remove="removeSecond"/>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, provide } from 'vue';

import characters from '../characters.json';

import CharacterCard from './components/CharacterCard.vue';
import CharacterList from './components/CharacterList.vue';

let firstCharacter = ref(null);
let secondCharacter = ref(null);
let allSelected = ref(false)

function selectCharacter(character) {
  if (!firstCharacter.value) {
    firstCharacter.value = character;
  } else if (firstCharacter.value && !secondCharacter.value) {
    secondCharacter.value = character;
  }

  if (firstCharacter.value && secondCharacter.value) {
    allSelected.value = true;
  }
}

function removeFirst() {
  firstCharacter.value = null;
  allSelected.value = false;
}

function removeSecond() {
  secondCharacter.value = null;
  allSelected.value = false;
}

provide('firstCharacter', firstCharacter);
provide('secondCharacter', secondCharacter);
provide('allSelected', allSelected);
provide('selectCharacter', selectCharacter);
</script>

<style scoped>
.background-image {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.header {
  position: relative;
  background-color: black;
  padding: 5px 2rem 1rem 2rem;
}

.content {
  position: relative;
  background-color: rgba(1, 1, 1, 0.4);
  margin-top: 1rem;
  padding-block: 1rem;
}

.title-container {
  justify-self: center;
}

.title {
  font-family: pirulen;
  transform: scale(1, 1.2);
  color: white;
}

.subtitle {
  margin-top: 10px;
  margin-bottom: 0;
  text-decoration-line: line-through;
}

.undertitle {
  font-family: industry_black;
  color: white;
  -webkit-text-stroke: 2px black;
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
