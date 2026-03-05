<template>
  <v-footer class="bg-grey-darken-4 text-white mt-10">
    <v-container>
      <v-row justify="center" no-gutters>
        <v-col cols="12" md="6" class="text-center text-md-left">
          <p><strong>Estudiante:</strong> Oscar Eduardo Flores García</p>
          <p><strong>Matrícula:</strong> 1190681</p>
        </v-col>
        <v-col cols="12" md="6" class="text-center text-md-right">
          <p>{{ fechaActual }}</p>
          <p>&copy; Todos los derechos reservados</p>
        </v-col>
      </v-row>
    </v-container>
  </v-footer>
</template>

<script setup lang="ts">
const fechaActual = new Date().toLocaleDateString('es-ES', {
  year: 'numeric', month: 'long', day: 'numeric'
})
</script>