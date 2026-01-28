<script setup>
import { ref, computed } from 'vue';

const name = 'Vue dinamico'
const stylecolor = 'color: blueviolet'
const arraycolores = ['red', 'blue', 'green', 'yellow']
const activo = true
const arrayFrutas = ["🍎", "🍌", "🍉", "🍓", "🍒"];


 const arrayfutas = [
        {
            name: "Manzana",
            price: "$1.00",
            description: "Una manzana",
        },
        {
            name: "Pera",
            price: "$2.00",
            description: "Una pera",
        },
        {
            name: "Naranja",
            price: "$3.00",
            description: "Una naranja",
        },
    ];

  const objetoFruta = {
    name: "Mango",
    price: "$4.00",
    description: "Un mango",
  };


  const arrayFrutasstock = [
    {
        name: "Manzana",
        price: "$1.00",
        description: "Una manzana",
        stock: 0,
    },
    {
        name: "Pera",
        price: "$2.00",
        description: "Una pera",
        stock: 10,
    },
    {
        name: "Naranja",
        price: "$3.00",
        description: "Una naranja",
        stock: 20,
    },
];



const users = [
  {
    id: 1,
    name: 'Juan',
    posts: [
      { id: 1, title: 'Mi primer post' },
      { id: 2, title: 'Mi segundo post' },
    ]
  },
  {
    id: 2,
    name: 'Maria',
    posts: [
      { id: 3, title: 'Mi tercer post' },
      { id: 4, title: 'Mi cuarto post' },
    ]
  }
]

//metodos metods
const handleClick = () => {
  console.log('Boton clickeado');
}

const handleClick2 = message => {
  console.log(message);
}

const counter = ref(0);

const increment = () => {
  console.log('Incrementar');
  counter.value++;
  console.log(counter.value);
}

const decrement = () => counter.value--;

const reset = () =>  counter.value = 0; 

const classCounter = computed(() =>{
   if(counter.value === 0){
    return 'peru';
   } else if (counter.value > 0){
    return 'positivo';
   } else {
    return 'negativo';
   }
})


const dis = ref(false);
const arraynumbers = ref([]);

const add = () => arraynumbers.value.push(counter.value);

const dissabled = computed(() => {
  if(arraynumbers.value.length != null){
    arraynumbers.value.includes(counter.value) ? dis.value = true : dis.value = false;
  } else {
    dis.value = false;
  }
  return dis.value;
})
</script>




<template>
  <div class="container text-center mt-5">
    <h1>hola {{ name.toUpperCase() }}</h1>
    <h2>{{ arraycolores }}</h2>
    <h2 :style="stylecolor">Soy azul</h2>
    <h2 :style="`color: ${arraycolores[1]}`">Soy azul</h2>
    <h2>{{ activo? "estoy activo" : "estoy inactivo"  }}</h2>
    <p v-if="!activo">estoy inactivo</p>
  
    <!-- v-else tiene que estar en seguido de un v-if -->
    <h2 v-if="activo === true" :style="`color: ${arraycolores[3]}`">Estoy Activo</h2>
    <p v-else-if="activo === false" :style="`color: ${arraycolores[3]}`">Estoy inactivo</p>
    <p v-else>Estoy indeciso</p>
  
    <!-- v-show muestra o deja de mostrar elementos -->
    <h2 v-show="activo">Estoy activo v-show</h2>
  
    <!-- v-for -->
    <ul class="list-group my-3">
      <li class="list-group-item"
         v-for="(fruta, index) in arrayFrutas" :key ="index">
        {{ index + 1 }} - {{ fruta + 1 }}
        
      </li>
    </ul>
  
  
    <ul class="list-group my-3">
      <li class="list-group-item"
        v-for="fruta in arrayfutas" :key="fruta.name">
        {{ fruta.name }} - {{ fruta.price }} - {{ fruta.description }}
      </li>
    </ul>
  
  
    <ul class="list-group my-3">
      <li class="list-group-item"
        v-for="(value, propiedad, index) in objetoFruta" :key="value">
      {{ index }} - {{propiedad}} : {{ value }}
  
      </li>
    </ul>
  
  <!-- v-if + v-for --> 
    <ul class="list-group my-3">
      <template v-for="item in arrayFrutasstock" :key="item.name">
        <li class="list-group-item"
          v-if="item.stock > 0">{{ item.name }} - {{ item.price }}</li>
      </template>
    </ul>
  
  
  <!-- v-for anidados -->
    <div>
      <h2>Lista de usuarios:</h2>
      <ul class="list-group">
        <template
          v-for="(user, index) in users"
          :key="user.id"
        >
          <li class="list-group-item">
            <h3>{{ user.name }}</h3>
            <ul class="list-group">
              <template
                v-for="(post, index) in user.posts"
                :key="post.id"
              >
                <li class="list-group">{{ post.title }}</li>
              </template>
            </ul>
          </li>
        </template>
      </ul>
    </div>
  
  
    <div class="btn-group">
      <!-- v-on / @-->
     <button v-on:click="handleClick" class="btn btn-secondary">Activame 1</button>
     <button @click="handleClick" class="btn btn-secondary">Activame 2</button>
   
     <button @click="handleClick2('me diste clik güey')" class="btn btn-secondary">Activame 3</button>
   
   <!-- modificadores de eventos -->
     <button @click.right.prevent="handleClick" class="btn btn-secondary">Activame right</button>
     <button @click="handleClick" class="btn btn-secondary">Activame left</button>
     <button @click.middle="handleClick" class="btn btn-secondary">Activame middel</button>
   </div>
  
    
  <!-- reactividad VUE -->
   <h2 :style="`color: ${counter > 0? arraycolores[2]:arraycolores[0]}`">{{ counter }}</h2>
   <h2 :class="counter > 0 ? 'positivo' : 'negativo'">{{ counter }}</h2>
   <h2 :class="classCounter">{{ counter }}</h2>

   <div class="btn-group">
     <button @click="increment" class="btn btn-secondary">Incremento</button>
     <button @click="decrement" class="btn btn-secondary">Decremento</button>
     <button @click="reset" class="btn btn-secondary">Resetear</button>
     <button @click="add" :disabled="dissabled" class="btn btn-secondary">Agregar</button>
   </div>
  
   <h1>{{ arraynumbers }}</h1>
  
   <ul class="list-group">
    <li class="list-group-item"
      v-for="(number, index) in arraynumbers" :key="index">
      {{ number }}
    </li>
   </ul>
  </div>


</template>


<style>
h1 {
  color: blue;
}
.positivo {
  color: green;
}
.negativo {
  color: red;
}
.peru {
  color: peru;
}
</style>