<template>
  <div>
    <h1 style="text-align: center; color: white;">AJEDREZ PARA LOS QUE LES SABEN </h1>
    <!-- ClientOnly es vital para que Three.js no choque con el servidor -->
    <ClientOnly>
      <TableroJuego />
    </ClientOnly>
  </div>
</template>

<style>
body { background: #1a1a1a; margin: 0; }
</style>