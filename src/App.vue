<script setup></script>

<template>
  <!-- article main container -->
  <article class="main-container">
    <!-- article header -->
    <header>
      <h1 class="title">Final del Open de Australia</h1>
    </header>
    <!-- article content -->
    <main class="content">
      <div class="image">
        <img src="https://placehold.co/600x400" alt="Open Australia" />
      </div>
      <div class="text">
        Lorem ipsum dolor sit, amet consectetur adipisicing elit. Provident excepturi autem quaerat
        vitae dolorum, fugiat aperiam nobis, reiciendis neque est, laborum blanditiis nemo natus
        illo numquam repellat possimus perferendis at.
      </div>
    </main>
    <!-- article footer -->
    <footer>
      <p>Lorem, ipsum dolor sit amet consectetur adipisicing elit.</p>
    </footer>
  </article>
</template>

<style scoped>
/* * {
  border: 1px solid red;
} */

.main-container {
  max-width: 300px;
  border: 1px solid black;
  background: paleturquoise;
}

header {
  text-align: center;
  padding: 10px;
}

.title {
  font-size: 24px;
}

.image {
  text-align: center;
}

img {
  width: 100%;
}

main {
  padding: 10px;
}

footer {
  padding: 10px;
}
</style>
