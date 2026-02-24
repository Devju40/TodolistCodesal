<script setup lang="ts">
import { ref } from 'vue'
import type { Equipamento } from './types/Equipamentos';
import Grafico from './grafico.vue';


let id = 0;


const ListaEquipamento = ref<Equipamento[]>([])



const nomeEquipamento = ref('')
const marcaEquipamento = ref('');
const funciona = ref(false)

const enviou = ref<boolean>(false)



function addEquipamentos () {
  enviou.value = false
  if (nomeEquipamento.value && marcaEquipamento.value !== '') {
     ListaEquipamento.value.push ({
        id: id++,
        dispositivo: nomeEquipamento.value,
        marca: marcaEquipamento.value, 
        funciona: funciona.value
    })

    nomeEquipamento.value = ''
    marcaEquipamento.value = ''
    funciona.value = false
    
  } else {
    enviou.value = true
    // alert('Digite em todos os campos')
  }
   

}


function deletaEquipamento (equipamentoRemove: Equipamento) {
  ListaEquipamento.value = ListaEquipamento.value.filter((e) => e !== equipamentoRemove)
}


 
</script>

<template>

<Grafico :dados-equipamento="ListaEquipamento"/>



<div class="max-w-4xl mx-auto p-4 space-y-6">
<div class="bg-gray-100 w-full   text-center " >
      <h1>Cadastro de aparelhos Codesal</h1>
      <p>Insira os dados do aparelho celular da CODESAL</p>
    </div>
  <div class="text">

<div class="w-full h64 bg-gray-300 border-2 text-center" >
  <ul class="divide-y divide-gray-200">
    <li v-for=" equipamento in ListaEquipamento" :key="equipamento.id" class="flex justify-between items-center p-4">
      {{ equipamento.dispositivo }} - {{ equipamento.marca }} 
      <button @click="deletaEquipamento(equipamento)" class="bg-red-500 w-8 h-8  text-white  border-2"  >x</button>
    </li>
  </ul>
</div>

    <form @submit.prevent>
      
      <div class=" w-full  flex flex-col items-center">
        <label class="text-center">Modelo do aparelho:</label><br>
        <label v-if="enviou && nomeEquipamento === ''" class="text-center bg-red-400">Preencha os dados do aparelho:</label><br>
        <input 
          type="text" 
          placeholder="Exemplo: Iphone 6 Plus" 
          v-model="nomeEquipamento"
          class="bg-gray-50 border border-gray-300  round px-2 py-1 w-70">
      </div>

      <div class=" w-full  flex flex-col items-center">
        <label >Marca Do Aparelho:</label>
        <label v-if="enviou && marcaEquipamento === ''" class="text-center bg-red-400">Preencha os dados da marca:</label><br>
        <input 
          type="text" 
          placeholder="Apple" 
          v-model="marcaEquipamento"
        class="bg-gray-50 border border-gray-300  round px-2 py-1 w-70" >
        <br>
              <div>
        <span>Está funcionando?</span>
        <label>
          <input type="checkbox" v-model="funciona">
        </label>
      </div>
      </div>

      <div class="w-full  flex justify-center h-" >
              <button @click="addEquipamentos" class="bg-blue-600 text-white font-semibold py-2 px-4 rounded-lg hover:bg-blue-700 transition-colors duration-300">
        <span>Enviar Equipamento</span>
      </button>
      </div>

    </form>
  </div>
</div>



    
</template>
   