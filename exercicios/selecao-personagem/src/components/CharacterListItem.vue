<template>
    <button
    :disabled="firstCharacter?.id == character.id
    || secondCharacter?.id == character.id
    || allSelected == true"

    v-on:click="selectCharacter(character)"
    >
        <img :src="character.listImage" :alt="character.name">
    </button>
</template>

<script setup>
import { inject, defineProps } from 'vue';

const selectCharacter = inject('selectCharacter');
const firstCharacter = inject('firstCharacter');
const secondCharacter = inject('secondCharacter');
const allSelected = inject('allSelected');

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

    border: none;

    &:hover {
        box-shadow: 0 0 2px 2px red;
    }

    &:disabled {
        pointer-events: none;
        opacity: 40%;
        cursor: auto;
        box-shadow: none;
    }
}

button img {
    width: var(--button-width);
    height: var(--button-height);
    object-fit: cover;
}
</style>
