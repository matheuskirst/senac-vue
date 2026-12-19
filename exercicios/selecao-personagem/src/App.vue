<template>
  <img class="background-image" :src="backgroundImageUrl" alt="level image">

  <AppHeader :levels="levels"/>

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

import characters from '../data/characters.json';
import levels from '../data/levels.json'

import AppHeader from './components/AppHeader.vue';
import CharacterCard from './components/CharacterCard.vue';
import CharacterList from './components/CharacterList.vue';

let firstCharacter = ref(null);
let secondCharacter = ref(null);
let allSelected = ref(false)

let backgroundImageUrl = ref(levels[0].imageUrl);

function selectCharacter(character) {
  if (allSelected.value == true) {
    return
  }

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
}

.content {
  position: relative;
  background-color: rgba(1, 1, 1, 0.4);
  margin-top: 1rem;
  padding-block: 1rem;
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
