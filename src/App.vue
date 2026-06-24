<script setup>
import { useI18n } from 'vue-i18n'

const { locale, t } = useI18n()

const switchLanguage = () => {
  locale.value = locale.value === 'ru' ? 'en' : 'ru'
}
</script>

<template>
  <div class="container">
    <h1>{{ t('title') }}</h1>

    <p>{{ t('description') }}</p>

    <button @click="switchLanguage">
      {{ t('changeLanguage') }}
    </button>

    <div class="card">
      <h2>{{ t('country') }}: Japan</h2>
      <p>{{ t('capital') }}: Tokyo</p>
      <p>{{ t('language') }}: Japanese</p>
    </div>
  </div>
</template>

<style>
body {
  font-family: Arial, sans-serif;
  background: #f4f4f4;
}

.container {
  max-width: 700px;
  margin: 40px auto;
  text-align: center;
}

button {
  padding: 10px 20px;
  margin: 20px 0;
  cursor: pointer;
}

.card {
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 0 10px #ccc;
}
</style>