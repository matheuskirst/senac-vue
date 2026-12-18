<template>
    <header class="header">
        <div class="title-container">
            <h1 class="title">TREPANG²</h1>
            <h2 class="subtitle">BREAK THE CYCLE</h2>
        </div>

        <!-- <div class="levels-container">
            <label for="levels">Missões</label>
            <select name="levels" id="levels-select">
            </select>
        </div> -->
    </header>    
</template>

<script setup>

</script>

<style>
.header {
  position: relative;
  background-color: black;
  padding: 5px 2rem 1rem 2rem;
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
  justify-self: center;
}
</style>
