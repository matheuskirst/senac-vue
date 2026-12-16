## Exercício seleção de personagem naruto

## Requisitos
- Deve ter um logo na parte de cima da tela
- Deve ter um titulo na parte de cima da tela
- Na parte central da tela, deve haver uma área de seleção de personagens, exibindo a foto de listagem do personagem. Pode exibir mais informações. Ao clicar em um personagem, ele deve ser selecionado e exibido como personagem 1 ou personagem 2.
    - Se não houver nenhum personagem selecionado deve ir para personagem 1.
    - Se houver personagem 1, deve ir para o 2.
    - Se os 2 personagens estiverem já selecionados, não deve ser possível selecionar outro.
- No lado esquerdo da tela deve ser exibido o personagem 1 e no lado direito da tela deve ser exibido o personagem 2. Usar a imagem de detalhe.
- Deve haver um botão de remover abaixo dos personagens 1 e 2. Deve remover o respectivo personagem sem alterar o outro selecionado.

## Util
Dentro de `arquivos-uteis` há:
- `background-naruto.jpeg` imagem de fundo do site
- `logo-home.png` logo do site
- `personagens.json` arquivo json com todos os personagens
- `njnaruto.ttf` arquivo para importar a fonte do naruto

---
Como importar a fonte
```css
@font-face {
  font-family: naruto;
  src: url('../fonts/njnaruto.ttf');
}

h1 {
  font-family: naruto
}

```

Como importar e usar arquivo json no vue
```vue
<script setup>
import personagens from './naruto.json'
</script>

<template>
  <ul>
    <li v-for="personagem in personagens" :key="personagem.id">
      {{ personagem.name }}
    </li>
  </ul>
</template>
```

## Layout sugerido
Dentro da pasta `design` existe um arquivo com o layout sugerido.

## Para desenvolver
- Crie um projeto dentro do seu próprio repositório com os comandos no `readme.md` na raiz desse repositório.
- Coloque as imagens e o arquivo de fonte dentro de `/assets`.
- Coloque o arquivo json dentro da pasta raíz do projeto criado.