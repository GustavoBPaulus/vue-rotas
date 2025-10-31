<script setup>
const produtos = ref([
  {
    id:1,
    nome: 'Notebook'
  },
  {
    id:2,
    nome: 'Celular'
  },
  {
    id:3,
    nome: 'Liquidificador'
  },
  {
    id:4,
    nome: 'batedeira'
  }
]);

</script>

<template>
  <div>
    <h1>Produtos</h1>
    <ul>
      <li v-for="produto in produtos" :key="produto.id">
      <h2>{{produto.nome}}</h2>
        <router-link :to="{name: 'Detalhes', params: {id: produto.id}}">Ver detalhes</router-link>/
      </li>
    </ul>
  </div>
</template>

<style scoped>
a{
  color: blue;
}

</style>