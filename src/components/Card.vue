<script setup>
const props = defineProps(['calculaValor', 'estado']);
</script>
<template>
    <div class="container mt-5">
    <div class="card bg-info">
    <h1 class="card-title text-light text-center position-sticky">Calculadora aritmética</h1>
    <div class="card-body d-flex justify-content-center mb-4 mt-4 rounded-3" >
        
        <input :value="props.estado.valor1" @input="evento => props.estado.valor1 = Number(evento.target.value)" class="me-5 rounded-3" type="number" placeholder="insira o primeiro número">
        <input :value="props.estado.valor2" @input="evento => props.estado.valor2 = Number(evento.target.value)" class="rounded" type="number" placeholder="insira o segundo número">
        
        <select class="ms-5" :value="props.estado.escolha" @change="evento => props.estado.escolha = evento.target.value">
        <option value="1">soma </option>
        <option value="2">subtração </option>
        <option value="3">multiplicação </option>
        <option value="4">divisão </option>
        </select>
        
    </div>
    <h4 class="d-flex justify-content-center text-light">
        resultado:
        {{ props.calculaValor }}
    </h4>
</div>
</div>
</template>