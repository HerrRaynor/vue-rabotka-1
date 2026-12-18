<script setup>
import { ref } from 'vue'

const number = ref('')
const result = ref('')
const error = ref('')

function factorize() {
  error.value = ''
  result.value = ''

  const str = number.value.trim()
  if (str === '') {
    error.value = 'Введите число'
    return
  }

  const num = Number(str)
  if (isNaN(num) || !Number.isInteger(num) || num <= 0) {
    error.value = 'Введите целое положительное число больше нуля'
    return
  }

  if (num === 1) {
    result.value = '1 (не имеет простых множителей)'
    return
  }

  const factors = []
  let n = num

  for (let d = 2; d * d <= n; d++) {
    while (n % d === 0) {
      factors.push(d)
      n = n / d
    }
  }

  if (n > 1) {
    factors.push(n)
  }

  result.value = `${num} = ${factors.join(' · ')}`
}
</script>

<template>
  <div class="task">
    <h2>Разложение на множители</h2>

    <div class="field">
      <label>
        Число:
        <input v-model="number" type="text" placeholder="Введите целое положительное число" />
      </label>
    </div>

    <button class="task-button" @click="factorize">Разложить</button>

    <div v-if="error" class="error">{{ error }}</div>
    <div v-if="result" class="result">{{ result }}</div>
  </div>
</template>