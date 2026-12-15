<template>
    <div class="item">
        <p>{{ tarefa.id }} - Título: {{ tarefa.titulo }}</p>
        <p>Descrição: {{ tarefa.descricao }}</p>
        <p>Completa: {{ tarefa.completado ? "Sim" : "Não"}}</p>
    </div>
</template>

<script>
export default {
    name: "ItemTarefa",
    props: {
        indice: Number,
        tarefa: Object
    }
}
</script>

<style scoped>
.item {
    margin-top: 1rem;
}

p {
    margin: 0;
}
</style>
