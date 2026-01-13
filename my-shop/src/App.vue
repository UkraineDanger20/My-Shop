<template>
  <div id="app">
    <ProductCard
      name="Українська вишиванка"
      description="Стильна вишиванка з традиційними орнаментами."
      :price="1500"
      image="
https://example.com/vyshyvanka.jpg
"
    />
  </div>
</template>

<script>
import ProductCard from './components/ProductCard.vue';

export default {
  name: 'App',
  components: {
    ProductCard
  }
};
</script>

<style>
#app {
  display: flex;
  justify-content: center;
  margin-top: 40px;
}
</style> 
<template>
  <div id="app">
    <ProductList />
  </div>
</template>

<script>
import ProductList from './components/ProductList.vue';

export default {
  name: 'App',
  components: {
    ProductList
  }
};
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style> 