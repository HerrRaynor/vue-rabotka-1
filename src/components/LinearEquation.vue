<script setup>
import { ref } from 'vue'

const a = ref('')
const b = ref('')
const result = ref('')
const error = ref('')

function solve() {
  error.value = ''
  result.value = ''

  const aStr = a.value.trim()
  const bStr = b.value.trim()

  if (aStr === '' || bStr === '') {
    error.value = 'Введите корректные числа'
    return
  }

  const numA = Number(aStr)
  const numB = Number(bStr)

  if (isNaN(numA) || isNaN(numB)) {
    error.value = 'Введите корректные числа'
    return
  }

  if (numA === 0) {
    if (numB === 0) {
      result.value = 'Бесконечно много решений (любое x)'
    } else {
      result.value = 'Нет решений'
    }
  } else {
    const x = -numB / numA
    result.value = `x = ${x}`
  }
}
</script>

<template>
  <div class="task">
    <h2>Линейное уравнение ax + b = 0</h2>

    <div class="field">
      <label>a: <input v-model="a" type="text" placeholder="Введите a" /></label>
    </div>
    <div class="field">
      <label>b: <input v-model="b" type="text" placeholder="Введите b" /></label>
    </div>

    <button class="task-button" @click="solve">Решить</button>

    <div v-if="error" class="error">{{ error }}</div>
    <div v-if="result" class="result">{{ result }}</div>
  </div>
</template>