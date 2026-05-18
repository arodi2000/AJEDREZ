<script setup>
import * as THREE from 'three'
import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js'
import { onBeforeUnmount, onMounted, ref } from 'vue'

const contenedor3D = ref(null)

let escena, camara, renderizador, controles, animacionId
let raycaster, raton
let arregloCasillas = []
let piezaJugador = null
let posicionObjetivo = new THREE.Vector3(0, 0, 0)

const manejarResize = () => {
  if (!contenedor3D.value) return
  const ancho = window.innerWidth
  const alto = window.innerHeight - 150
  camara.aspect = ancho / alto
  camara.updateProjectionMatrix()
  renderizador.setSize(ancho, alto)
}

// --- PERFILES TORNEADOS PARA PIEZAS PROFESIONALES (Staunton Style) ---
const generarPerfilPieza = tipo => {
  const puntos = []

  if (tipo === 'pedone') {
    // Peón Profesional
    puntos.push(new THREE.Vector2(0, 0))
    puntos.push(new THREE.Vector2(1.1, 0))
    puntos.push(new THREE.Vector2(1.1, 0.2))
    puntos.push(new THREE.Vector2(0.9, 0.3))
    puntos.push(new THREE.Vector2(0.8, 0.5))
    puntos.push(new THREE.Vector2(0.5, 1.2))
    puntos.push(new THREE.Vector2(0.7, 1.3))
    puntos.push(new THREE.Vector2(0.7, 1.5))
    puntos.push(new THREE.Vector2(0.4, 1.7))
    puntos.push(new THREE.Vector2(0, 1.7))
  } else if (tipo === 'torre') {
    // Torre con Almenas Realistas
    puntos.push(new THREE.Vector2(0, 0))
    puntos.push(new THREE.Vector2(1.2, 0))
    puntos.push(new THREE.Vector2(1.2, 0.3))
    puntos.push(new THREE.Vector2(1.0, 0.4))
    puntos.push(new THREE.Vector2(0.8, 0.6))
    puntos.push(new THREE.Vector2(0.7, 1.8))
    puntos.push(new THREE.Vector2(1.1, 2.0))
    puntos.push(new THREE.Vector2(1.1, 2.5))
    puntos.push(new THREE.Vector2(0.9, 2.5))
    puntos.push(new THREE.Vector2(0.9, 2.2))
    puntos.push(new THREE.Vector2(0, 2.2))
  } else if (tipo === 'alfiere') {
    // Alfil Estilizado
    puntos.push(new THREE.Vector2(0, 0))
    puntos.push(new THREE.Vector2(1.2, 0))
    puntos.push(new THREE.Vector2(1.2, 0.3))
    puntos.push(new THREE.Vector2(1.0, 0.4))
    puntos.push(new THREE.Vector2(0.7, 0.7))
    puntos.push(new THREE.Vector2(0.5, 1.6))
    puntos.push(new THREE.Vector2(0.8, 1.9))
    puntos.push(new THREE.Vector2(0.7, 2.5))
    puntos.push(new THREE.Vector2(0.4, 2.8))
    puntos.push(new THREE.Vector2(0.2, 3.0))
    puntos.push(new THREE.Vector2(0, 3.0))
  } else if (tipo === 'regina') {
    // Reina con Corona Curva
    puntos.push(new THREE.Vector2(0, 0))
    puntos.push(new THREE.Vector2(1.3, 0))
    puntos.push(new THREE.Vector2(1.3, 0.3))
    puntos.push(new THREE.Vector2(1.1, 0.5))
    puntos.push(new THREE.Vector2(0.8, 0.8))
    puntos.push(new THREE.Vector2(0.5, 2.2))
    puntos.push(new THREE.Vector2(0.9, 2.6))
    puntos.push(new THREE.Vector2(1.2, 3.2))
    puntos.push(new THREE.Vector2(0.8, 3.4))
    puntos.push(new THREE.Vector2(0, 3.4))
  } else if (tipo === 're') {
    // Rey Imperial
    puntos.push(new THREE.Vector2(0, 0))
    puntos.push(new THREE.Vector2(1.4, 0))
    puntos.push(new THREE.Vector2(1.4, 0.4))
    puntos.push(new THREE.Vector2(1.1, 0.6))
    puntos.push(new THREE.Vector2(0.9, 0.9))
    puntos.push(new THREE.Vector2(0.6, 2.4))
    puntos.push(new THREE.Vector2(1.1, 2.8))
    puntos.push(new THREE.Vector2(1.1, 3.4))
    puntos.push(new THREE.Vector2(0.7, 3.6))
    puntos.push(new THREE.Vector2(0, 3.6))
  }
  return puntos
}

const crearPiezaProfesional = (tipo, esBlanca) => {
  const grupo = new THREE.Group()

  // Material metálico premium pulido
  const material = new THREE.MeshStandardMaterial({
    color: esBlanca ? 0xefefef : 0x1f2731,
    metalness: 0.9, // Brillo metálico agresivo
    roughness: 0.15, // Superficie sumamente pulida y tersa
    envMapIntensity: 1.0
  })

  if (tipo === 'caballo') {
    // El caballo no se puede tornear en revolución, requiere un modelado orgánico combinado
    const baseGeo = new THREE.CylinderGeometry(1.2, 1.4, 0.4, 32)
    const base = new THREE.Mesh(baseGeo, material)
    base.position.y = 0.2
    grupo.add(base)

    const pechoGeo = new THREE.CylinderGeometry(0.6, 1.1, 1.4, 32)
    const pecho = new THREE.Mesh(pechoGeo, material)
    pecho.position.set(0, 1.0, -0.1)
    pecho.rotation.x = 0.2
    grupo.add(pecho)

    const cabezaGeo = new THREE.BoxGeometry(0.7, 0.9, 1.4)
    const cabeza = new THREE.Mesh(cabezaGeo, material)
    cabeza.position.set(0, 1.9, 0.3)
    cabeza.rotation.x = -0.3
    grupo.add(cabeza)

    const hocicoGeo = new THREE.CylinderGeometry(0.3, 0.45, 0.8, 16)
    const hocico = new THREE.Mesh(hocicoGeo, material)
    hocico.position.set(0, 1.8, 1.0)
    hocico.rotation.x = Math.PI / 2
    grupo.add(hocico)

    const orejaL = new THREE.Mesh(
      new THREE.ConeGeometry(0.15, 0.5, 4),
      material
    )
    orejaL.position.set(0.25, 2.4, -0.1)
    const orejaR = new THREE.Mesh(
      new THREE.ConeGeometry(0.15, 0.5, 4),
      material
    )
    orejaR.position.set(-0.25, 2.4, -0.1)
    grupo.add(orejaL, orejaR)
  } else {
    // Para el resto de piezas, usamos revolución matemática perfecta
    const perfil = generarPerfilPieza(tipo)
    const geometriaTorno = new THREE.LatheGeometry(perfil, 32) // 32 segmentos garantizan curvas perfectas
    const cuerpoMalla = new THREE.Mesh(geometriaTorno, material)
    grupo.add(cuerpoMalla)

    // Agregamos complementos esféricos que la revolución no cubre
    if (tipo === 'pedone') {
      const bolaGeo = new THREE.SphereGeometry(0.65, 32, 32)
      const bola = new THREE.Mesh(bolaGeo, material)
      bola.position.y = 2.2
      grupo.add(bola)
    } else if (tipo === 'alfiere') {
      const bolaAlfilGeo = new THREE.SphereGeometry(0.2, 16, 16)
      const bolaAlfil = new THREE.Mesh(bolaAlfilGeo, material)
      bolaAlfil.position.y = 3.1
      grupo.add(bolaAlfil)
    } else if (tipo === 're') {
      // Cruz del Rey perfectamente centrada
      const cruzV = new THREE.Mesh(
        new THREE.BoxGeometry(0.18, 0.6, 0.18),
        material
      )
      cruzV.position.y = 4.0
      const cruzH = new THREE.Mesh(
        new THREE.BoxGeometry(0.5, 0.18, 0.18),
        material
      )
      cruzH.position.y = 4.0
      grupo.add(cruzV, cruzH)
    } else if (tipo === 'regina') {
      const bolaReinaGeo = new THREE.SphereGeometry(0.25, 16, 16)
      const bolaReina = new THREE.Mesh(bolaReinaGeo, material)
      bolaReina.position.y = 3.6
      grupo.add(bolaReina)
    }
  }

  grupo.traverse(hijo => {
    if (hijo.isMesh) {
      hijo.castShadow = true
      hijo.receiveShadow = true
    }
  })

  return grupo
}

onMounted(() => {
  // 1. ESCENA Y CÁMARA
  escena = new THREE.Scene()
  escena.background = new THREE.Color(0xdcdcdc) // Entorno plata pulido

  const anchoInicial = window.innerWidth
  const altoInicial = window.innerHeight - 150

  camara = new THREE.PerspectiveCamera(
    40,
    anchoInicial / altoInicial,
    0.1,
    1000
  )
  camara.position.set(0, 32, 42)

  // 2. RENDERIZADOR
  renderizador = new THREE.WebGLRenderer({ antialias: true })
  renderizador.setSize(anchoInicial, altoInicial)
  renderizador.shadowMap.enabled = true
  renderizador.shadowMap.type = THREE.PCFSoftShadowMap // Sombras suaves premium
  contenedor3D.value.appendChild(renderizador.domElement)

  // 3. CONFIGURACIÓN DE LUCES (Estilo estudio fotográfico)
  const luzAmbiental = new THREE.AmbientLight(0xffffff, 0.7)
  escena.add(luzAmbiental)

  const luzFocal = new THREE.DirectionalLight(0xffffff, 1.8)
  luzFocal.position.set(20, 45, 15)
  luzFocal.castShadow = true
  luzFocal.shadow.mapSize.width = 2048
  luzFocal.shadow.mapSize.height = 2048
  luzFocal.shadow.bias = -0.001
  escena.add(luzFocal)

  // Luz de contra (Glint) trasera para acentuar los bordes de metal
  const luzContra = new THREE.DirectionalLight(0x00d2ff, 0.6)
  luzContra.position.set(-20, 20, -20)
  escena.add(luzContra)

  // 4. TABLERO NEÓN METÁLICO
  const tamañoCasilla = 4
  const geometriaCasilla = new THREE.PlaneGeometry(tamañoCasilla, tamañoCasilla)

  const materialBlanco = new THREE.MeshStandardMaterial({
    color: 0x00d2ff,
    roughness: 0.15,
    metalness: 0.4
  })
  const materialNegro = new THREE.MeshStandardMaterial({
    color: 0x0c192b,
    roughness: 0.35,
    metalness: 0.2
  })

  for (let fila = 0; fila < 8; fila++) {
    for (let col = 0; col < 8; col++) {
      const esBlanca = (fila + col) % 2 === 0
      const casilla = new THREE.Mesh(
        geometriaCasilla,
        esBlanca ? materialBlanco : materialNegro
      )
      casilla.rotation.x = -Math.PI / 2
      casilla.receiveShadow = true
      casilla.position.x = col * tamañoCasilla - 14
      casilla.position.z = fila * tamañoCasilla - 14
      casilla.position.y = 0
      escena.add(casilla)
      arregloCasillas.push(casilla)
    }
  }

  // 5. RENDERIZACIÓN DE LAS NUEVAS PIEZAS PROFESIONALES
  const acomodarPieza = (tipo, fila, col, esBlanca) => {
    const pieza = crearPiezaProfesional(tipo, esBlanca)

    const posX = col * tamañoCasilla - 14
    const posZ = fila * tamañoCasilla - 14

    pieza.position.set(posX, 0, posZ)

    if (tipo === 'torre' && fila === 0 && col === 0) {
      piezaJugador = pieza
      posicionObjetivo.copy(pieza.position)
    }

    escena.add(pieza)
  }

  const ordenMayores = [
    'torre',
    'caballo',
    'alfiere',
    'regina',
    're',
    'alfiere',
    'caballo',
    'torre'
  ]

  ordenMayores.forEach((tipo, col) => {
    acomodarPieza(tipo, 0, col, true)
    acomodarPieza(tipo, 7, col, false)
  })

  for (let i = 0; i < 8; i++) {
    acomodarPieza('pedone', 1, i, true)
    acomodarPieza('pedone', 6, i, false)
  }

  // 6. CONTROLES DE ÓRBITA E INTERACCIÓN
  raycaster = new THREE.Raycaster()
  raton = new THREE.Vector2()
  renderizador.domElement.addEventListener('pointerdown', alHacerClic)
  window.addEventListener('resize', manejarResize)

  controles = new OrbitControls(camara, renderizador.domElement)
  controles.enableDamping = true
  controles.maxPolarAngle = Math.PI / 2 - 0.05

  const animar = () => {
    animacionId = requestAnimationFrame(animar)
    controles.update()

    if (piezaJugador) {
      piezaJugador.position.x = THREE.MathUtils.lerp(
        piezaJugador.position.x,
        posicionObjetivo.x,
        0.1
      )
      piezaJugador.position.z = THREE.MathUtils.lerp(
        piezaJugador.position.z,
        posicionObjetivo.z,
        0.1
      )
    }

    renderizador.render(escena, camara)
  }
  animar()
})

function alHacerClic (event) {
  const limites = contenedor3D.value.getBoundingClientRect()
  raton.x = ((event.clientX - limites.left) / limites.width) * 2 - 1
  raton.y = -((event.clientY - limites.top) / limites.height) * 2 + 1

  raycaster.setFromCamera(raton, camara)
  const choques = raycaster.intersectObjects(arregloCasillas)

  if (choques.length > 0) {
    const casillaSeleccionada = choques[0].object
    posicionObjetivo.set(
      casillaSeleccionada.position.x,
      0,
      casillaSeleccionada.position.z
    )
  }
}

onBeforeUnmount(() => {
  cancelAnimationFrame(animacionId)
  window.removeEventListener('resize', manejarResize)
  if (renderizador) {
    renderizador.domElement.removeEventListener('pointerdown', alHacerClic)
    renderizador.dispose()
  }
})
</script>

<template>
  <div class="chess-container">
    <div class="ui-panel">
      <h1 class="main-title">AJEDREZ PARA LOS QUE LES SABEN</h1>
      <h2 class="sub-title">Ajedrez 3D UNA MEJOR EXPERIENCIA</h2>
      <p class="desc">A VER QUE TAN BUENO ERES</p>
    </div>
    <div ref="contenedor3D" class="render-area"></div>
  </div>
</template>

<style scoped>
.chess-container {
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: #e5e5e5;
  overflow: hidden;
  font-family: sans-serif;
}

.ui-panel {
  padding: 15px;
  text-align: center;
  background: linear-gradient(145deg, #e6e6e6, #ffffff);
  border-bottom: 3px solid #b5b5b5;
  box-shadow: 0px 4px 10px rgba(0, 0, 0, 0.05);
}

.main-title {
  margin: 0 0 5px 0;
  font-size: 1.4em;
  color: #333;
  letter-spacing: 2px;
  font-weight: bold;
}

.sub-title {
  margin: 0;
  font-size: 1.1em;
  color: #0099cc;
}

.desc {
  margin: 5px 0 0;
  font-size: 0.85em;
  color: #666;
  font-weight: 600;
}

.render-area {
  flex-grow: 1;
  width: 100%;
}
</style>
