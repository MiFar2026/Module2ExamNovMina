
<script>
export default {
  name: 'Pelicula',

  props: {
    pelicula: {
      type: Object,
      required: true
    }
  }
}
</script>

<template>
  <div class="tarjeta">

    <img
      :src="pelicula.imagen"
      :alt="pelicula.titulo"
      class="foto"
    >

    <h3>{{ pelicula.titulo }}</h3>

    <div class="linea"></div>

    <p><strong>Año:</strong> {{ pelicula.año }}</p>

    <p><strong>Director:</strong> {{ pelicula.director }}</p>

    <p><strong>Género:</strong> {{ pelicula.genero }}</p>

    <a
      :href="pelicula.trailer"
      target="_blank"
      rel="noopener noreferrer"
      class="boton-trailer"
    >
      Ver tráiler
    </a>

  </div>
</template>

<style scoped>
.tarjeta {
  background-color: #30291f;
  border: 1px solid #c49a45;
  border-radius: 10px;
  padding: 25px;
  transition: transform 0.3s;
}

.tarjeta:hover {
  transform: translateY(-5px);
}

.foto {
  width: 100%;
  height: 280px;
  object-fit: contain;
  background-color: #1c1915;
  border-radius: 5px;
  margin-bottom: 15px;
}

.tarjeta h3 {
  color: #d6ad55;
  font-size: 23px;
  margin-bottom: 15px;
}

.linea {
  height: 1px;
  background-color: #c49a45;
  margin-bottom: 15px;
}

.tarjeta p {
  margin-bottom: 12px;
  color: #f5e6c8;
  font-size: 16px;
}

.tarjeta strong {
  color: #d6ad55;
}

.boton-trailer {
  display: inline-block;
  margin-top: 15px;
  padding: 10px 20px;
  background-color: #c49a45;
  color: #1c1915;
  text-decoration: none;
  border-radius: 5px;
  font-weight: bold;
  transition: background-color 0.3s;
}

.boton-trailer:hover {
  background-color: #e8c875;
}
</style>
