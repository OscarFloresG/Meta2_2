<template>
  <v-card class="mx-auto" max-width="400">
    <v-img :src="urlImagen" height="200" cover>
      <template v-slot:placeholder>
        <v-row class="fill-height ma-0" align="center" justify="center">
          <v-progress-circular indeterminate color="grey-lighten-5"></v-progress-circular>
        </v-row>
      </template>
    </v-img>

    <v-card-item>
      <v-card-title>{{ titulo }}</v-card-title>
      <v-card-subtitle>Autor: {{ autor }}</v-card-subtitle>
    </v-card-item>

    <v-card-text>
      {{ descripcion }}
    </v-card-text>
  </v-card>
</template>

<script setup lang="ts">
defineProps<{
  urlImagen: string
  titulo: string
  descripcion: string
  autor: string
}>()
</script>