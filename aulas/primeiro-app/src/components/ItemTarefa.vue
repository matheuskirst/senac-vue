<template>
    <div class="item" :class="{'tarefa-concluida': tarefa.completado}">
        <img class="item-imagem" :src="tarefa.imgUrl" alt="">

        <div class="item-content">
            <h4>{{ tarefa.id }} - {{ tarefa.titulo }}</h4>
            <p>Descrição: {{ tarefa.descricao }}</p>
            <p>Completa: {{ tarefa.completado ? "Sim" : "Não"}}</p>
        </div>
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
h4 {
    margin: 0;
}

.item {
    display: flex;
    
    max-width: 650px;
    max-height: 300px;
    
    margin-top: 1rem;
    padding: 1rem;
    gap: 1rem;
    
    background-color: #403c61;
    border-radius: 8px;
    color: white;
}

.item-content {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    gap: 0.7rem;
}

.item-imagem {
    width: 70px;
    height: 70px;
}

.tarefa-concluida {
    border-right: 8px solid #008000;

    /* https://unused-css.com/blog/css-outer-glow/ */
    box-shadow: 0 0 20px 0.1px #44ff00;
}

p {
    margin: 0;
}
</style>
