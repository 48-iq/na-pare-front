<script setup lang="ts">

const cards = ref<{
  title: string
  description: string
  icon: string
  to: string
}[]>([{
  title: "Бронирование",
  description: "Забронируйте место в нашем антикафе",
  icon: "material-symbols-light:more-time",
  to: "/booking"
}])

</script>

<template>
<UPageGrid>
  <UPageCard
    v-for="(card, index) in cards"
    :key="index"
    v-bind="card"
  />
</UPageGrid>
</template>

<style scoped lang="sass">

</style>