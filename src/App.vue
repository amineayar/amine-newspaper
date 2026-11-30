<script setup>
import ArticleComponent from './components/ArticleComponent.vue'

const articles = [
  {
    title: 'Elecciones 29 Noviembre',
    color: 'yellow',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    title: 'Día después',
    color: 'green',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    title: 'Resultados electorales',
    color: 'blue',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    title: 'Acuerdos políticos',
    color: 'orange',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
    title: 'Participación ciudadana',
    color: 'pink',
    text: 'Texto de la noticia',
    footer: 'Pie del artículo',
  },
  {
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
      :title="articles[0].title"
      :color="articles[0].color"
      :text="articles[0].text"
      :footer="articles[0].footer"
    />
    <ArticleComponent
      :title="articles[1].title"
      :color="articles[1].color"
      :text="articles[1].text"
      :footer="articles[1].footer"
    />
    <ArticleComponent
      :title="articles[2].title"
      :color="articles[2].color"
      :text="articles[2].text"
      :footer="articles[2].footer"
    />
    <ArticleComponent
      :title="articles[3].title"
      :color="articles[3].color"
      :text="articles[3].text"
      :footer="articles[3].footer"
    />
    <ArticleComponent
      :title="articles[4].title"
      :color="articles[1].color"
      :text="articles[1].text"
      :footer="articles[1].footer"
    />
    <ArticleComponent
      :title="articles[2].title"
      :color="articles[2].color"
      :text="articles[2].text"
      :footer="articles[2].footer"
    />
    <ArticleComponent
      :title="articles[3].title"
      :color="articles[3].color"
      :text="articles[3].text"
      :footer="articles[3].footer"
    />
    <ArticleComponent
      :title="articles[4].title"
      :color="articles[4].color"
      :text="articles[4].text"
      :footer="articles[4].footer"
    />
    <ArticleComponent
      :title="articles[5].title"
      :color="articles[5].color"
      :text="articles[5].text"
      :footer="articles[5].footer"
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
