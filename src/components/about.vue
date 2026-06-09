<template>
  <div class="container py-5">
    <h2>Sobre mí</h2>
    <div class="row align-items-center">
      <!-- Imagen -->
      <div class="col-md-4 text-center">
        <img src="/perfil.profesional.jpeg" alt="Jesley" class="img-fluid rounded shadow">
      </div>

      <!-- Texto -->
      <div class="col-md-8">
        <p>
          Soy Jesley Moo Tun, estudiante de Tics en Entornos Virtuales y negocios Digitales.
          Me gusta el desarrollo web, el diseño UX/UI y la creación de contenido visual.
        </p>
        <h4>Habilidades</h4>
        <ul>
          <li>HTML, CSS, JavaScript</li>
          <li>Vue.js & Bootstrap</li>
          <li>GitHub </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "About"
}
</script>

<style scoped>
img {
  max-width: 100%;
  border-radius: 10px;
}
</style>
