<template>
  <div class="container py-5">
    <h2>Contacto</h2>
    <form>
      <div class="mb-3">
        <label for="name" class="form-label">Nombre</label>
        <input type="text" class="form-control" id="name">
      </div>
      <div class="mb-3">
        <label for="email" class="form-label">Email</label>
        <input type="email" class="form-control" id="email">
      </div>
      <div class="mb-3">
        <label for="message" class="form-label">Mensaje</label>
        <textarea class="form-control" id="message"></textarea>
      </div>
      <button type="submit" class="btn btn-primary">Enviar Mensaje</button>
    </form>

    <div class="mt-4">
      <p><strong>Email:</strong> jesleygeovannym@gmail.com</p>
      <p><strong>Teléfono:</strong> +51 984 806 5181</p>
      <p><strong>Dirección:</strong> Playa del Carmen</p>
    </div>
  </div>
</template>
