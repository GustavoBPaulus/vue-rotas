<script setup>
import {useRoute} from "vue-router";

const props = defineProps({
  id: String,

});
</script>
  <h1>Detalhes do produto</h1>
<p>ID: {{props.id}}</p>

<router-link to="/produtos">Voltar</router-link>
<template>

</template>

<style scoped>
a{
  color: blue;
}
</style>