<script setup lang="ts">
import { ref, onMounted, watch } from 'vue'
import * as echarts from 'echarts'
import type { Equipamento } from './types/Equipamentos'

const props = defineProps<{
  dadosEquipamento: Equipamento[]
}>()

const chartDom = ref<HTMLElement | null>(null)
let myChart: echarts.ECharts | null = null

// Função que traduz a lista para as colunas do gráfico
const atualizarGrafico = () => {
  if (myChart) {
    const funcionando = props.dadosEquipamento.filter(e => e.funciona).length
    const defeito = props.dadosEquipamento.filter(e => !e.funciona).length

    myChart.setOption({
      series: [
        {
          // No gráfico de barras, passamos apenas os números no array de dados
          data: [funcionando, defeito]
        }
      ]
    })
  }
}

// O vigia que avisa o gráfico se a lista mudar
watch(() => props.dadosEquipamento, () => {
  atualizarGrafico()
}, { deep: true })

onMounted(() => {
  if (chartDom.value) {
    myChart = echarts.init(chartDom.value)

    const option = {
      title: { text: 'Status de Aparelhos - CODESAL', left: 'center' },
      tooltip: { trigger: 'axis' },
      xAxis: {
        type: 'category',
        data: ['Funcionando', 'Com Defeito'] // Os nomes das colunas
      },
      yAxis: {
        type: 'value' // O eixo que mostra os números
      },
      series: [
        {
          name: 'Quantidade',
          type: 'bar', // Define que o gráfico é de barras
          data: [0, 0], // Começa zerado
          itemStyle: {
            color: '#2563eb', // Um azul bacana para as barras
            borderRadius: [5, 5, 0, 0] // Arredonda só o topo das barras
          }
        }
      ]
    }

    myChart.setOption(option)
    atualizarGrafico()
  }
})
</script>

<template>
  <div class="p-4 bg-white rounded-xl shadow-lg border border-gray-100">
    <div ref="chartDom" style="width: 100%; height: 400px;"></div>
  </div>
</template>