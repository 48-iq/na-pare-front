<script setup lang="ts">

definePageMeta({
  layout: 'landing',
})



</script>

<template>
<UPage>
  <UPageSection title="Добро пожаловать в нашу обитель"/>

  

  <LandingText/>
  <UContainer class="mt-25">
    <UPageHeader class="flex justify-center" title="Ништяки"/>
    <LandingCards/>
  </UContainer>
</UPage>
</template>

<style scoped>
</style>
