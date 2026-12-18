<template>
    <div class="characters-container">
        <CharacterListItem v-for="character in characters" v-bind:key="character.id" :character="character"/>
    </div>
</template>

<script setup>
import { defineProps } from 'vue';

import CharacterListItem from './CharacterListItem.vue';

defineProps({
    characters: {
        type: Array,
        default: () => [],
    },
});
</script>

<style scoped>
.characters-container {
    display: flex;
    gap: 1rem;
    max-width: 400px;
    flex-wrap: wrap;

    justify-content: center;
}
</style>
