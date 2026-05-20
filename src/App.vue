<script setup>
import { reactive } from 'vue';
import Card from './components/Card.vue';


  const estado = reactive ({
    valor1: '',
    valor2: '',
    escolha: ''
  })
  
  function calculaValor() {
    
    const { valor1, valor2, escolha } = estado;
    
    switch(escolha) {
      case '1':
        return valor1 + valor2;
        case '2':
          return valor1 - valor2;
          case '3':
            return valor1 * valor2; 
            case '4':
              return valor1 / valor2;
            }
          }
          
  

</script>

<template>
  <Card :estado="estado" :calcula-valor="calculaValor()" />
</template>

<style scoped>
  h4 {
    font-size: 60px;
  }
</style>
