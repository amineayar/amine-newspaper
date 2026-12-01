<script setup>
import ArticleComponent from './components/ArticleComponent.vue'

const articles = [
  {
    id: 0,
    title: 'Elecciones 29 Noviembre',
    color: 'yellow',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    id: 1,
    title: 'Día después',
    color: 'green',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    id: 2,
    title: 'Resultados electorales',
    color: 'blue',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    id: 3,
    title: 'Acuerdos políticos',
    color: 'orange',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    id: 4,
    title: 'Participación ciudadana',
    color: 'pink',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    id: 5,
    title: 'Perspectivas de futuro',
    color: 'lightgray',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    id: 6,
    title: 'Perspectivas de futuro',
    color: 'lightgray',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
]
</script>

<template>
  <h1>Digital Articles</h1>
  <div class="main-container">
    <ArticleComponent
      v-for="article in articles"
      :key="article.id"
      :title="article.title"
      :color="article.color"
      :text="article.text"
      :footer="article.footer"
    />
  </div>
</template>

<style scoped>
.main-container {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}
</style>
