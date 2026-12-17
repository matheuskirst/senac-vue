<template>
    <div class="card">
        <h1>{{ character.name }}</h1>
        <img :src="character.detailImage" :alt="character.name">
        <button v-on:click="$emit('remove')">Remover</button>
    </div>
</template>

<script setup>
import { defineProps } from 'vue';

defineProps({
    character: { type: Object },
});
</script>

<style scoped>
.card {
    display: flex;
    flex-direction: column;

    min-width: 240px;
    height: 400px;

    color: white;
    
    img {
        height: 100%;
    }

    button {
        border: none;
        cursor: pointer;
    }
}
</style>
