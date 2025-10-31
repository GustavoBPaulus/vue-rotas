<template>
<div>
  <header>
    <nav>
      <ul>
        <li><router-link to="/">Home</router-link></li>
        <li><router-link to="/sobre">Sobre</router-link></li>
        <li><router-link :to="{name: 'Contato'}">Contato</router-link></li>
      </ul>
    </nav>
  </header>
  <router-view/>
</div>
</template>

<style>
body, html {
  margin: auto;
}
header{
  background-color: rgb(24,124,64);
}
ul{
  margin: 0;
  padding: 1rem;
  display: flex;
  gap: 1rem;
  list-style: none;
  color: white;
}
a{
  color: white;
  text-decoration: none;
}
.router-link-active{
  color: rgb(2, 244 , 54);
}
</style>