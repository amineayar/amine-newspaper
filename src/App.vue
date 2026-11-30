<script setup>
import ArticleComponent from './components/ArticleComponent.vue'
</script>

<template>
  <h1>Digital Articles</h1>
  <div class="main-container">
    <ArticleComponent
      title="Elecciones 29N"
      color="yellow"
      text="Texto de la noticia"
      footer="Pie del artículo"
    />
    <ArticleComponent title="¿El invierno no llega o si?" color="green" />
    <ArticleComponent />
    <ArticleComponent />
    <ArticleComponent />
    <ArticleComponent />
    <ArticleComponent />
    <ArticleComponent />
    <ArticleComponent />
    <ArticleComponent />
  </div>
</template>

<style scoped>
.main-container {
  display: flex;
  gap: 10px;
  flex-wrap: wrap;
}
</style>
