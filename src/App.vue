<template>
  <v-app>
    <MiHeader />

    <v-main>
      <router-view />
    </v-main>

    <MiFooter />
  </v-app>
</template>

<script setup lang="ts">
import MiHeader from '@/components/MiHeader.vue'
import MiFooter from '@/components/MiFooter.vue'
</script>