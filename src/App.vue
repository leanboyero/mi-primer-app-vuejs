<script setup>

//libreria para usar ref
import { ref, computed } from 'vue';


//variables
const msg = 'Hello';
const atributo = 'color: red;';
const activo=true;
const objetoFrutas = [{
  nombre: 'Manzana',
  precio: 10,
  descripcion: 'Fruta roja y dulce',
  stock: 100,
  id: 1
}, {
  nombre: 'Banana',
  precio: 5,
  descripcion: 'Fruta amarilla y dulce',
  stock: 200,
  id: 2
}, {
  nombre: 'Naranja',
  precio: 8,
  descripcion: 'Fruta naranja y cítrica',
  stock: 150,
  id: 3
}, {
  nombre: 'Pera',
  precio: 12,
  descripcion: 'Fruta verde y jugosa',
  stock: 80,
  id: 4
}, {
  nombre: 'Uva',
  precio: 15,
  descripcion: 'Fruta pequeña y dulce',
  stock: 300,
  id: 5
}];

//methods
const handleClick = (msg) => {
  console.log(msg);
}

///////// Counter
const counter = ref(0);

const incriment = () => {
  counter.value++;
}

const decrement = () => {
  counter.value--;
}

const reset = () => {
  counter.value = 0;
}

const classCounter = computed(() => {
  if(counter.value > 0) return 'positive';
  if(counter.value < 0) return 'negative';
  return 'zero';
});

const arrayFavoritos = ref([]);
const add = (counter) => {
  arrayFavoritos.value.push(counter);
}

const bloquearBtnAdd = computed(() => {
  const numSeartch = arrayFavoritos.value.find(num => num === counter.value);
  /*if (numSeartch=== 0) {
    return true;
  }
  return numSeartch ? true : false;*/
  return numSeartch || numSeartch === 0;
});

</script>
<template>
  <div class="container text-center mt-3">
  <h1>{{ msg }}</h1>
  <h2 :style="atributo">Hola bebbe</h2>
  <h3>{{ 
    activo ? 'Activo' : 'Inactivo'
  }}</h3>
  <h3 v-if="activo">Activo</h3>
  <h3 v-else>Inactivo</h3>
  <ul class="list-grop">
    <template v-for="(fruta, index) in objetoFrutas" :key="index">
      <li v-if="fruta.stock > 100" class="list-group-item">
        {{ fruta.nombre }} - {{ fruta.precio }} - {{ fruta.descripcion }} - {{ fruta.stock }}
      </li>
    </template>
  </ul>
  <button @click="handleClick('Hola me diste click')">Activame</button>
  <br>
    <h2 :class="classCounter">{{ counter }}</h2>
    <div class="btn-group" >
    <button @click="incriment" class="btn btn-success">Aumentar</button>
    <button @click="decrement" class="btn btn-danger">Disminuir</button>
    <button @click="reset" class="btn btn-warning">Resetear</button>
    <button @click="add(counter)" :disabled="bloquearBtnAdd" class="btn btn-primary">Agregar</button>
    </div>
    <br>
    <ul class="list-group mt-4">
      <li v-for="(num, index) in arrayFavoritos" :key="index" class="list-group-item">
        {{ num }}
      </li>
    </ul>
  </div>
    </template>

<style>
  h1 {
    color: #23352d;
  }
  .positive{
    color: green;
  }
  .negative{
    color: red;
  }
  .zero{
    color: black;
  }
</style>