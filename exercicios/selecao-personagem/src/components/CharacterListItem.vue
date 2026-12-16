<template>
    <button v-on:click="onSelectCharacter(character)">
        <img :src="character.listImage" :alt="character.name">
    </button>
</template>

<script setup>
import { inject, defineProps } from 'vue';

const onSelectCharacter = inject('onSelectCharacter');

defineProps({
    character: { type: Object },
});
</script>

<style scoped>
* {
    --button-width: 110px;
    --button-height: 170px;
}

button {
    width: var(--button-width);
    height: var(--button-height);

    display: flex;
    justify-content: center;
    align-items: center;

    cursor: pointer;
    padding: 0;

    border: 1px solid darkslategray;

    &:hover {
        box-shadow: 0 0 2px 2px red;
    }
}

button img {
    width: var(--button-width);
    height: var(--button-height);
    object-fit: cover;
}
</style>
