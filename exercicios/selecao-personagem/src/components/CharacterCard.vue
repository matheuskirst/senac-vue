<template>
    <div class="card">
        <div class="card-title">
            <h1>{{ character.name }}</h1>
        </div>
        <div class="card-content">
            <img :src="character.detailImage" :alt="'Image/GIF of ' + character.name">
        </div>
        <button class="btn-close" v-on:click="$emit('remove')">Remover</button>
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
    align-items: center;

    width: 310px;
    height: 500px;

    color: white;
}

.card-title {
    width: 100%;
    background-color: black;

    h1 {
        margin-block: 10px;
        font-family: industry_black;
    }
}

.card-content {
    width: 100%;
    height: 100%;
    background-color: black;

    img {
        max-width: 90%;
        height: 95%;
        object-fit: cover;
    }

}

.btn-close {
    width: 100px;
    height: 60px;
    cursor: pointer;
    border: 1px solid #a6a6a6;
    background-color: #2f2f2f;

    color: #a6a6a6;
    font-size: medium;
    margin-top: 1rem;
}
</style>
