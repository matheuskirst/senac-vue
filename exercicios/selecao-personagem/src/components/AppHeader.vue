<template>
    <header class="header">
        <div class="title-container">
            <h1 class="title">TREPANG²</h1>
            <h2 class="subtitle">BREAK THE CYCLE</h2>
        </div>

        <div class="levels-container">
            <label for="levels">Missões</label>
            <select name="levels" id="levels-select">
              <option v-for="level in levels" :key="level.id" :value=level.id>{{level.name}}</option>
            </select>
        </div>
    </header>    
</template>

<script setup>
import { defineProps } from 'vue';

defineProps({
  levels: {
    type: Array,
    default: () => [],
  },
});
</script>
<style>
.header {
  display: grid;
  grid-template-columns: 1fr auto 1fr;
  position: relative;
  background-color: black;
  padding: 5px 2rem 1rem 2rem;
  align-items: center;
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

.title-container {
  grid-column: 2;
  justify-self: center;
}

.levels-container {
  grid-column: 3;
  justify-self: end;
  align-self: center;

  display: flex;
  flex-direction: column;
  gap: 10px;
  color: white;
  font-size: larger;
  margin-right: 3rem;
  align-items: flex-start;

  select {
    font-size: large;
  }
}
</style>
