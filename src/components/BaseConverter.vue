<script setup>
import { ref } from 'vue'

const inputNumber = ref('')
const fromBase = ref(10)
const toBase = ref(2)
const result = ref('')
const error = ref('')

function digitValue(char) {
  const code = char.charCodeAt(0)
  if (code >= 48 && code <= 57) return code - 48
  return -1
}

function convert() {
  error.value = ''
  result.value = ''

  const str = inputNumber.value.trim()

  if (str === '') {
    error.value = 'Введите число'
    return
  }

  const baseFrom = fromBase.value
  const baseTo = toBase.value

  if (str.includes('.') || str.includes(',')) {
    error.value = 'Число должно быть целым'
    return
  }

  let isNegative = false
  let s = str

  if (s[0] === '-') {
    isNegative = true
    s = s.slice(1)
  }

  if (s === '') {
    error.value = 'Некорректное число'
    return
  }

  for (let ch of s) {
    const val = digitValue(ch)

    if (val === -1 || val >= baseFrom) {
      error.value = `Некорректная цифра «${ch}» для системы счисления с основанием ${baseFrom}`
      return
    }
  }

  let decimal = 0

  for (let i = 0; i < s.length; i++) {
    const val = digitValue(s[i])
    decimal = decimal * baseFrom + val
  }

  if (isNegative) decimal = -decimal

  if (decimal === 0) {
    result.value = '0'
    return
  }

  const absDecimal = Math.abs(decimal)
  const digits = []
  let n = absDecimal

  while (n > 0) {
    digits.push(n % baseTo)
    n = Math.floor(n / baseTo)
  }

  digits.reverse()

  const resultStr = digits.map((d) => d.toString()).join('')
  result.value = (isNegative ? '-' : '') + resultStr
}
</script>

<template>
  <div class="task">
    <h2>Перевод из одной системы исчисления в другую</h2>

    <div class="field">
      <label>
        Число:
        <input v-model="inputNumber" type="text" placeholder="Введите число" />
      </label>
    </div>

    <div class="field">
      <label>
        Из системы:
        <select v-model.number="fromBase">
          <option v-for="b in 9" :key="b" :value="b + 1">{{ b + 1 }}</option>
        </select>
      </label>
    </div>

    <div class="field">
      <label>
        В систему:
        <select v-model.number="toBase">
          <option v-for="b in 9" :key="b" :value="b + 1">{{ b + 1 }}</option>
        </select>
      </label>
    </div>

    <button class="task-button" @click="convert">Перевести</button>

    <div v-if="error" class="error">{{ error }}</div>
    <div v-if="result" class="result">Результат: {{ result }}</div>
  </div>
</template>