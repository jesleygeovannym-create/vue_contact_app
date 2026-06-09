<template>
  <div class="container py-5">
    <h1 class="text-center fw-bold mb-5">Galería de Proyectos</h1>

    <div class="row justify-content-center">
      <div class="col-md-4 mb-4" v-for="project in projects" :key="project.title">
        <div class="card shadow-sm border-0">
          <img :src="project.image" class="card-img-top rounded-top" alt="Proyecto">
          <div class="card-body text-center">
            <h5 class="card-title fw-bold">{{ project.title }}</h5>
            <p class="card-text text-muted">{{ project.description }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      projects: [
        { title: "Base de Datos", description: "Uso de DB MySQL.", image: "/bases-datos-avanzadas.jpg"},
        { title: "App en Vue.js", description: "Aplicación interactiva con Vue Router.", image: "/App-vue.png" },
        { title: "Diseño UX/UI", description: "Prototipo en Figma.", image: "/figma.png" },
        { title: "Diseño Blender", description: "Objeto 3D.", image: "/blender.png" },
        { title: "UNITY", description: "Importacion de objetos de unity a Android", image: "/Unity.png" },
        { title: "Modelo de Camiseta", description: "Creación de camisetas.", image: "/camisa.png" },
      ]
    }
  }
}
</script>

<style scoped>
.card {
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}
.card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.15);
}
h1 {
  color: #1a1a1a;
}
</style>
