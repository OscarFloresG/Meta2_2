📸 Mi Portafolio Fotográfico y Generador de Perros
Este proyecto es una aplicación web moderna desarrollada para la materia de DESARROLLO DE APLICACIONES WEB. Consiste en la migración de un sitio estático de Bootstrap a un entorno profesional utilizando Vue 3, Vuetify 3 y TypeScript.

🚀 Características y Componentes
La aplicación cumple con los siguientes requerimientos técnicos:

Arquitectura SFC: Implementación de componentes de archivo único (Single File Components) para una mejor organización.

AppHeader: Encabezado responsivo con logo (v-avatar) y título de aplicación.

TarjetaConImagen: Componente reutilizable que recibe props para mostrar imágenes, autores y descripciones personalizadas.

TablaDeDatos: Visualización legible de habilidades técnicas y experiencia del estudiante.

Consumo de APIs:

Picsum API: Generación de imágenes aleatorias con manejo de estados de carga (v-slot:placeholder) y errores.

Dog CEO API: Página secundaria para generar fotos de perros mediante peticiones asíncronas.

AppFooter: Pie de página dinámico que muestra datos personales y la fecha actual mediante JavaScript.

📸 Capturas de Pantalla
Vista Principal (Picsum API)
![Vista Principal](./capturas/principal1.png)

Tabla de Perfil y Footer
![Vista Principal](./capturas/principal2.png)

Página de Perros (Dog API)
![Generador de Perros](./capturas/perros.png)

🛠️ Instalación y Ejecución
Sigue estos pasos para correr el proyecto localmente:

1. Prerrequisitos
Asegúrate de tener instalado Node.js (versión 18 o superior).

2. Clonar el repositorio
Bash
git clone https://github.com/tu-usuario/migracion-vuetify.git
cd migracion-vuetify
3. Instalar dependencias
Este proyecto utiliza npm (o pnpm según tu preferencia).

Bash
npm install
4. Ejecutar en modo desarrollo
Bash
npm run dev
Una vez ejecutado, abre tu navegador en http://localhost:3000.

5. Construir para producción
Bash
npm run build
📂 Estructura del Proyecto
Plaintext
src/
├── components/     # Componentes reutilizables (Header, Footer, Tarjeta, Tabla)
├── pages/          # Páginas principales (index.vue, PerrosPage.vue)
├── router/         # Configuración de Vue Router para la navegación
├── plugins/        # Configuración de Vuetify y temas
└── App.vue         # Componente raíz (Layout principal)
👨‍💻 Autor
Nombre: Oscar Eduardo Flores García

Matrícula: 1190681

Materia: Desarrollo de Aplicaciones Web