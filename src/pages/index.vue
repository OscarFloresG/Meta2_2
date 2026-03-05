<template>

  <v-main>
    <v-container>
      <v-alert v-if="error"  type="error" closable class="mb-5">
        Hubo un error al conectar con la API de Picsum.
      </v-alert>

      <v-row>
        <v-col v-for="(foto, i) in fotosMostradas" :key="i" cols="12" md="6">
          <TarjetaConImagen 
            :url-imagen="foto.download_url"
            :titulo="'Fotografía ' + (i + 1)"
            :autor="foto.author"
            descripcion="Esta imagen fue obtenida desde Picsum."
          />
        </v-col>
      </v-row>

      <v-row justify="center" class="my-10">
        <v-btn 
          color="success" 
          size="x-large" 
          :loading="cargando" 
          :disabled="cargando"
          prepend-icon="mdi-refresh"
          @click="obtenerFotosNuevas"
        >
          Actualizar Imágenes
        </v-btn>
      </v-row>

      <v-row>
        <v-col cols="12">
          <h2 class="text-h4 mb-4">Perfil Profesional</h2>
          <TablaDeDatos />
        </v-col>
      </v-row>
    </v-container>
  </v-main>

</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'

import TarjetaConImagen from '@/components/TarjetaConImagen.vue'
import TablaDeDatos from '@/components/TablaDeDatos.vue'

interface Foto {
  id: string;
  author: string;
  download_url: string;
}

const fotosMostradas = ref<Foto[]>([])
const cargando = ref(false)
const error = ref(false)

const obtenerFotosNuevas = async () => {
  cargando.value = true
  error.value = false
  
  try {
    const res = await fetch('https://picsum.photos/v2/list?page=1&limit=50')
    if (!res.ok) throw new Error('Error en la red')
    
    const datos: Foto[] = await res.json()
    
    const idx1 = Math.floor(Math.random() * 25)
    const idx2 = Math.floor(Math.random() * 25) + 25

    const d1 = datos[idx1]
    const d2 = datos[idx2]

    if (d1 && d2) {
      const formatUrl = (id: string) => `https://picsum.photos/id/${id}/300/200`
      
      fotosMostradas.value = [
        { 
          id: d1.id, 
          author: d1.author, 
          download_url: formatUrl(d1.id) 
        },
        { 
          id: d2.id, 
          author: d2.author, 
          download_url: formatUrl(d2.id) 
        }
      ]
    } else {
      throw new Error('No se encontraron imágenes en la respuesta')
    }
    
  } catch (e) {
    error.value = true 
    console.error("Error al obtener fotos:", e)
  } finally {
    cargando.value = false
  }
}

onMounted(obtenerFotosNuevas)
</script>