<template>
    <button>{{ text }}</button>
</template>

<script>
export default {
    name: "AppButton",

    props: {
        text: String
    }
}
</script>

<style scoped>
button {
    min-width: 50px;
    min-height: 25px;
    background-color: #29297e;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;

    &:hover {
        filter: brightness(70%);
    }
}
</style>
