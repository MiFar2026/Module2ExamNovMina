
<template>
  <div class="pagina">

    <header>
      <h1>OLD IS GOLD</h1>
      <p>The classics never die.</p>
    </header>

    <main>
      <h2>Our Classic Movies</h2>

      <div class="contenedor-peliculas">
        <Pelicula
          v-for="pelicula in peliculas"
          :key="pelicula.id"
          :pelicula="pelicula"
        />
      </div>
    </main>

    <footer>
      <p>Old is Gold - Classic Movie Collection</p>
    </footer>

  </div>
</template>

<script>
import Pelicula from './components/Pelicula.vue'

export default {
  name: 'App',

  components: {
    Pelicula
  },

  data() {
    return {
      peliculas: [
        {
          id: 1,
          titulo: 'Gone with the Wind',
          año: 1939,
          director: 'Victor Fleming',
          genero: 'Romance / Drama',
          imagen: '/fotos/gone.png',
          trailer: 'https://www.imdb.com/es-es/video/vi581873433/?playlistId=tt0031381&ref_=tt_ov_ov_vi'
        },
        {
          id: 2,
          titulo: 'The Godfather',
          año: 1972,
          director: 'Francis Ford Coppola',
          genero: 'Crimen / Drama',
          imagen: '/fotos/godf.png',
          trailer: 'https://www.imdb.com/es-es/video/vi1348706585/'
        },
        {
          id: 3,
          titulo: 'Casablanca',
          año: 1942,
          director: 'Michael Curtiz',
          genero: 'Romance / Drama',
          imagen: '/fotos/casa.png',
          trailer: 'https://www.filmin.es/pelicula/casablanca'
        },
        {
          id: 4,
          titulo: '12 Angry Men',
          año: 1957,
          director: 'Sidney Lumet',
          genero: 'Drama / Misterio',
          imagen: '/fotos/Angry.png',
          trailer: 'https://www.imdb.com/es-es/video/vi2924462873/?playlistId=tt0050083&ref_=tt_ov_ov_vi'
        }
      ]
    }
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Georgia, serif;
  background-color: #1c1915;
  color: #f5e6c8;
}

.pagina {
  min-height: 100vh;
}

header {
  text-align: center;
  padding: 50px 20px;
  background-color: #100e0b;
  border-bottom: 2px solid #c49a45;
}

header h1 {
  font-size: 45px;
  color: #d6ad55;
  letter-spacing: 5px;
}

header p {
  margin-top: 12px;
  font-style: italic;
  color: #e8d8b8;
}

main {
  padding: 40px 20px;
  max-width: 1100px;
  margin: auto;
}

main h2 {
  text-align: center;
  color: #d6ad55;
  margin-bottom: 30px;
}

.contenedor-peliculas {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 25px;
}

footer {
  text-align: center;
  padding: 25px;
  color: #c49a45;
  border-top: 1px solid #c49a45;
  margin-top: 40px;
}

@media (max-width: 600px) {
  .contenedor-peliculas {
    grid-template-columns: 1fr;
  }

  header h1 {
    font-size: 32px;
  }
}
</style>
