<template>
  <v-container class="text-center">
    <h2 class="text-h4 mb-5">Generador de Perros Aleatorios</h2>
    
    <v-row justify="center">
      <v-col cols="12" md="6">
        <v-card class="pa-3">
          <v-img 
            :src="imgurl" 
            height="400" 
            cover 
            class="rounded-lg bg-grey-lighten-2"
          >
            <template v-slot:placeholder>
              <v-row class="fill-height ma-0" align="center" justify="center">
                <v-progress-circular indeterminate color="grey-lighten-5"></v-progress-circular>
              </v-row>
            </template>
          </v-img>

          <v-card-actions class="justify-center mt-4">
            <v-btn 
              color="blue" 
              variant="elevated" 
              @click="cambiarPerro"
            >
              Cambiar perro
            </v-btn>
          </v-card-actions>
        </v-card>
      </v-col>
    </v-row>
  </v-container>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

const imgurl = ref<string>('')

const cambiarPerro = async () => {
  try {
    const response = await fetch('https://dog.ceo/api/breeds/image/random')
    const data = await response.json()
    imgurl.value = data.message
  } catch (error) {
    console.error("Error al obtener el perro:", error)
  }
}

onMounted(() => {
  cambiarPerro()
})
</script>