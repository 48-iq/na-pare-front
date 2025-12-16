<script setup lang="ts">

definePageMeta({
  layout: 'landing',
})



</script>

<template>
<UPage>
  <h2 class="p-10 flex justify-center text-5xl text-primary font-bold">Добро пожаловать в нашу обитель</h2>
  <UContainer class="mt-20">
    <LandingMenu/>
  </UContainer>
  <LandingText class="my-20"/>
  <h2 class="mt-25 mb-5 flex justify-center text-5xl text-primary font-bold">Ништяки</h2>
  <LandingCards/>
</UPage>
</template>

<style scoped>
</style>
