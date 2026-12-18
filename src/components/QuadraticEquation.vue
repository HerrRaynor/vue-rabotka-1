<script setup>
import { ref } from 'vue'

const a = ref('')
const b = ref('')
const c = ref('')
const result = ref('')
const error = ref('')

function solve() {
  error.value = ''
  result.value = ''

  const aStr = a.value.trim()
  const bStr = b.value.trim()
  const cStr = c.value.trim()

  if (aStr === '' || bStr === '' || cStr === '') {
    error.value = 'Введите корректные числа'
    return
  }

  const numA = Number(aStr)
  const numB = Number(bStr)
  const numC = Number(cStr)

  if (isNaN(numA) || isNaN(numB) || isNaN(numC)) {
    error.value = 'Введите корректные числа'
    return
  }

  if (numA === 0) {
    if (numB === 0) {
      if (numC === 0) {
        result.value = 'Бесконечно много решений (любое x)'
      } else {
        result.value = 'Нет решений'
      }
    } else {
      result.value = `Уравнение линейное, x = ${-numC / numB}`
    }
    return
  }

  const D = numB * numB - 4 * numA * numC

  if (D < 0) {
    result.value = 'Нет действительных корней'
  } else if (D === 0) {
    result.value = `x = ${-numB / (2 * numA)}`
  } else {
    const x1 = (-numB + Math.sqrt(D)) / (2 * numA)
    const x2 = (-numB - Math.sqrt(D)) / (2 * numA)
    result.value = `x1 = ${x1}, x2 = ${x2}`
  }
}
</script>

<template>
  <div class="task">
    <h2>Квадратное уравнение ax² + bx + c = 0</h2>

    <div class="field">
      <label>a: <input v-model="a" type="text" placeholder="Введите a" /></label>
    </div>
    <div class="field">
      <label>b: <input v-model="b" type="text" placeholder="Введите b" /></label>
    </div>
    <div class="field">
      <label>c: <input v-model="c" type="text" placeholder="Введите c" /></label>
    </div>

    <button class="task-button" @click="solve">Решить</button>

    <div v-if="error" class="error">{{ error }}</div>
    <div v-if="result" class="result">{{ result }}</div>
  </div>
</template>