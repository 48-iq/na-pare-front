<script setup lang="ts">
import bart from '@/assets/img/bart-simpson-512.svg'

const advantages = computed<{
  text: string
  name: string
}[]>(() => [{
  text: 'Плойка',
  name: 'basil:gamepad-outline'
}, {
  text: 'WIFI',
  name: 'material-symbols-light:wifi'
}, {
  text: 'D&D',
  name: 'streamline-freehand:role-playing-games-icon-weapon-equipment-crate-chest'
}, {
  text: 'Настольные игры',
  name: 'streamline-freehand:board-game-dice-pawn'
}, {
  text: 'Безлемит на кофе',
  name: 'lineicons:coffee-cup'
}])

</script>

<template>
<UPageHeader class="text-3xl">
  <span class="flex justify-center font-bold" >
    Наши преимущества
  </span>
</UPageHeader>
<UMarquee class="py-4" :overlay="false" :pause-on-hover="true">
  <UCard v-for="card in advantages" :key="card.text" class="w-48 h-48" variant="landing">
    <template #default>
      <div class="flex items-center justify-center">
        <Icon :name="card.name" class="w-16 h-16" alt="картинка"/>
      </div>
    </template>
    <template #footer>
      <span class="flex justify-center">{{ card.text }}</span>
    </template>
  </UCard>
</UMarquee>
</template>

<style scoped>

</style>