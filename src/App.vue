<script setup>
import { ref } from 'vue'
import LinearEquation from './components/LinearEquation.vue'
import QuadraticEquation from './components/QuadraticEquation.vue'
import Factorization from './components/Factorization.vue'
import BaseConverter from './components/BaseConverter.vue'

const activeTab = ref('linear')
console.log("abbc");

</script>

<template>
  <div class="app">
    <h1>Практическая работа №5</h1>

    <div class="workspace">
      <div class="menu-left">
        <button
          @click="activeTab = 'linear'"
          :class="{ active: activeTab === 'linear' }"
        >
          Линейное уравнение
        </button>
        <button
          @click="activeTab = 'quadratic'"
          :class="{ active: activeTab === 'quadratic' }"
        >
          Квадратное уравнение
        </button>
      </div>

      <div class="content">
        <LinearEquation v-if="activeTab === 'linear'" />
        <QuadraticEquation v-if="activeTab === 'quadratic'" />
        <Factorization v-if="activeTab === 'factorization'" />
        <BaseConverter v-if="activeTab === 'converter'" />
      </div>

      <div class="menu-right">
        <button
          @click="activeTab = 'factorization'"
          :class="{ active: activeTab === 'factorization' }"
        >
          Разложение на множители
        </button>
        <button
          @click="activeTab = 'converter'"
          :class="{ active: activeTab === 'converter' }"
        >
          Перевод систем исчисления
        </button>
      </div>
    </div>
  </div>
</template>