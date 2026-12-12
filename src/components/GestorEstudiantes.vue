<script setup>
import { ref, reactive, computed } from 'vue'

// ---------- Datos iniciales ----------
const CUPO_MAXIMO = 10
const carreras = ['Sistemas', 'Diseño', 'Administración', 'Contabilidad']
const estudiantes = ref([])
// Cada estudiante: { id, nombre, carrera, calificacion }

let siguienteId = 1 // id que va aumentando: 1, 2, 3...

// ---------- Parte 1: Formulario ----------
const formulario = reactive({
  nombre: '',
  carrera: '',
  calificacion: '',
})

// Para mostrar los errores solo después de que el usuario toque el campo
const tocado = reactive({
  nombre: false,
  carrera: false,
  calificacion: false,
})

const errorNombre = computed(() => {
  if (formulario.nombre === '') return 'El nombre es obligatorio'
  if (formulario.nombre.length < 3) return 'El nombre debe tener al menos 3 letras'
  return ''
})

const errorCarrera = computed(() => {
  if (formulario.carrera === '') return 'Debes elegir una carrera'
  return ''
})

const errorCalificacion = computed(() => {
  const nota = formulario.calificacion
  // v-model.number deja '' si el campo está vacío
  if (nota === '' || nota === null || typeof nota !== 'number' || Number.isNaN(nota)) {
    return 'La calificación es obligatoria y debe ser un número'
  }
  if (nota < 0 || nota > 10) return 'La calificación debe estar entre 0 y 10'
  return ''
})

// Mismo nombre (sin distinguir mayúsculas) en la misma carrera
const esDuplicado = computed(() => {
  if (formulario.nombre === '' || formulario.carrera === '') return false
  const nombre = formulario.nombre.toLowerCase()
  return estudiantes.value.some(
    (est) => est.nombre.toLowerCase() === nombre && est.carrera === formulario.carrera,
  )
})

const lugaresDisponibles = computed(() => CUPO_MAXIMO - estudiantes.value.length)
const cursoLleno = computed(() => lugaresDisponibles.value <= 0)

const textoLugares = computed(() =>
  lugaresDisponibles.value === 1
    ? 'Queda 1 lugar'
    : `Quedan ${lugaresDisponibles.value} lugares`,
)

const puedeAgregar = computed(
  () =>
    errorNombre.value === '' &&
    errorCarrera.value === '' &&
    errorCalificacion.value === '' &&
    !esDuplicado.value &&
    !cursoLleno.value,
)

// Acción: agregar estudiante
function agregarEstudiante() {
  if (!puedeAgregar.value) return

  estudiantes.value.push({
    id: siguienteId++,
    nombre: formulario.nombre,
    carrera: formulario.carrera,
    calificacion: formulario.calificacion,
  })

  // Limpiar el formulario
  formulario.nombre = ''
  formulario.carrera = ''
  formulario.calificacion = ''
  tocado.nombre = false
  tocado.carrera = false
  tocado.calificacion = false
}

// ---------- Parte 2: Lista ----------
// Función con parámetro: el color depende de la nota de CADA fila
function claseCalificacion(nota) {
  if (nota >= 6) return 'nota-verde'
  if (nota >= 4) return 'nota-naranja'
  return 'nota-roja'
}

function eliminarEstudiante(id) {
  estudiantes.value = estudiantes.value.filter((est) => est.id !== id)
}

function cambiarNota(est, cambio) {
  const nueva = est.calificacion + cambio
  if (nueva < 0 || nueva > 10) return
  est.calificacion = nueva
}

// ---------- Parte 3: Filtros combinados ----------
const filtroCarrera = ref('Todas')
const busqueda = ref('')
const filtroEstado = ref('todos') // 'todos' | 'aprobados' | 'reprobados'

const estudiantesFiltrados = computed(() => {
  const texto = busqueda.value.trim().toLowerCase()

  return estudiantes.value.filter((est) => {
    const coincideCarrera =
      filtroCarrera.value === 'Todas' || est.carrera === filtroCarrera.value
    const coincideNombre = est.nombre.toLowerCase().includes(texto)
    const coincideEstado =
      filtroEstado.value === 'todos' ||
      (filtroEstado.value === 'aprobados' && est.calificacion >= 6) ||
      (filtroEstado.value === 'reprobados' && est.calificacion < 6)

    return coincideCarrera && coincideNombre && coincideEstado
  })
})

// ---------- Parte 4: Resumen ----------
const total = computed(() => estudiantes.value.length)

const promedioNumero = computed(() => {
  if (total.value === 0) return null
  const suma = estudiantes.value.reduce((acc, est) => acc + est.calificacion, 0)
  return suma / total.value
})

const promedio = computed(() =>
  promedioNumero.value === null ? '—' : promedioNumero.value.toFixed(1),
)

const promedioBajo = computed(
  () => promedioNumero.value !== null && promedioNumero.value < 6,
)

const aprobados = computed(
  () => estudiantes.value.filter((est) => est.calificacion >= 6).length,
)
const reprobados = computed(
  () => estudiantes.value.filter((est) => est.calificacion < 6).length,
)

const mejorEstudiante = computed(() => {
  if (total.value === 0) return null
  return estudiantes.value.reduce((mejor, est) =>
    est.calificacion > mejor.calificacion ? est : mejor,
  )
})

const textoMejorEstudiante = computed(() =>
  mejorEstudiante.value
    ? `${mejorEstudiante.value.nombre} (${mejorEstudiante.value.calificacion})`
    : '—',
)

// ---------- Parte 6: Borrar todo ----------
function borrarTodo() {
  estudiantes.value = []
}
</script>

<template>
  <main class="contenedor">
    <h1>Gestor de estudiantes</h1>

    <!-- Parte 4: Resumen del grupo -->
    <section class="tarjeta resumen">
      <div class="dato">
        <span class="etiqueta">Total</span>
        <strong>{{ total }}</strong>
      </div>
      <div class="dato">
        <span class="etiqueta">Promedio</span>
        <strong :class="{ 'nota-roja': promedioBajo }">{{ promedio }}</strong>
      </div>
      <div class="dato">
        <span class="etiqueta">Aprobados</span>
        <strong>{{ aprobados }}</strong>
      </div>
      <div class="dato">
        <span class="etiqueta">Reprobados</span>
        <strong>{{ reprobados }}</strong>
      </div>
      <div class="dato">
        <span class="etiqueta">Mejor estudiante</span>
        <strong>{{ textoMejorEstudiante }}</strong>
      </div>
      <p class="mostrando">
        Mostrando {{ estudiantesFiltrados.length }} de {{ total }} estudiantes
      </p>
    </section>

    <!-- Parte 1: Formulario -->
    <section class="tarjeta">
      <h2>Registrar estudiante</h2>

      <form class="formulario" @submit.prevent="agregarEstudiante">
        <div class="campo">
          <label for="nombre">Nombre</label>
          <input
            id="nombre"
            type="text"
            v-model.trim="formulario.nombre"
            @blur="tocado.nombre = true"
            placeholder="Ej: Ana Pérez"
          />
          <p v-if="tocado.nombre && errorNombre" class="error">{{ errorNombre }}</p>
        </div>

        <div class="campo">
          <label for="carrera">Carrera</label>
          <select
            id="carrera"
            v-model="formulario.carrera"
            @blur="tocado.carrera = true"
          >
            <option value="" disabled>Selecciona una carrera</option>
            <option v-for="carrera in carreras" :key="carrera" :value="carrera">
              {{ carrera }}
            </option>
          </select>
          <p v-if="tocado.carrera && errorCarrera" class="error">{{ errorCarrera }}</p>
        </div>

        <div class="campo">
          <label for="calificacion">Calificación (0 a 10)</label>
          <input
            id="calificacion"
            type="number"
            step="0.1"
            v-model.number="formulario.calificacion"
            @blur="tocado.calificacion = true"
            placeholder="Ej: 8"
          />
          <p v-if="tocado.calificacion && errorCalificacion" class="error">
            {{ errorCalificacion }}
          </p>
        </div>

        <p v-if="esDuplicado" class="error">Ese estudiante ya existe</p>

        <div class="accion">
          <button type="submit" class="btn-principal" :disabled="!puedeAgregar">
            Agregar estudiante
          </button>
          <span v-if="cursoLleno" class="error">El curso está lleno</span>
          <span v-else class="lugares">{{ textoLugares }}</span>
        </div>
      </form>
    </section>

    <!-- Parte 3: Filtros -->
    <section class="tarjeta filtros">
      <h2>Filtros</h2>

      <div class="fila-filtros">
        <select v-model="filtroCarrera">
          <option value="Todas">Todas</option>
          <option v-for="carrera in carreras" :key="carrera" :value="carrera">
            {{ carrera }}
          </option>
        </select>

        <input type="text" v-model="busqueda" placeholder="Buscar por nombre..." />
      </div>

      <div class="botones-estado">
        <button
          :class="{ activo: filtroEstado === 'todos' }"
          @click="filtroEstado = 'todos'"
        >
          Todos
        </button>
        <button
          :class="{ activo: filtroEstado === 'aprobados' }"
          @click="filtroEstado = 'aprobados'"
        >
          Aprobados
        </button>
        <button
          :class="{ activo: filtroEstado === 'reprobados' }"
          @click="filtroEstado = 'reprobados'"
        >
          Reprobados
        </button>
      </div>
    </section>

    <!-- Parte 2 y 5: Lista y mensajes de lista vacía -->
    <section class="tarjeta">
      <div class="encabezado-lista">
        <h2>Lista de estudiantes</h2>
        <!-- Parte 6: Borrar todo (v-show + :disabled) -->
        <button
          v-show="estudiantes.length > 0"
          class="btn-peligro"
          :disabled="estudiantes.length === 0"
          @click="borrarTodo"
        >
          Borrar todo
        </button>
      </div>

      <p v-if="estudiantes.length === 0" class="vacio">Aún no hay estudiantes</p>
      <p v-else-if="estudiantesFiltrados.length === 0" class="vacio">
        No hay estudiantes con esos filtros
      </p>
      <ul v-else class="lista">
        <li v-for="est in estudiantesFiltrados" :key="est.id" class="fila">
          <div class="info">
            <span class="nombre">
              {{ est.nombre }}
              <span v-if="est.calificacion === 10">⭐</span>
            </span>
            <span class="carrera">{{ est.carrera }}</span>
          </div>

          <span class="nota" :class="claseCalificacion(est.calificacion)">
            {{ est.calificacion }}
          </span>

          <div class="botones-fila">
            <button :disabled="est.calificacion <= 0" @click="cambiarNota(est, -1)">
              −1
            </button>
            <button :disabled="est.calificacion >= 10" @click="cambiarNota(est, 1)">
              +1
            </button>
            <button class="btn-peligro" @click="eliminarEstudiante(est.id)">✕</button>
          </div>
        </li>
      </ul>
    </section>
  </main>
</template>

<style scoped>
.contenedor {
  max-width: 760px;
  margin: 0 auto;
  padding: 24px 16px 48px;
}

h1 {
  text-align: center;
  margin-bottom: 20px;
}

h2 {
  margin: 0 0 12px;
  font-size: 1.15rem;
}

.tarjeta {
  background: #fff;
  border-radius: 12px;
  padding: 18px;
  margin-bottom: 16px;
  box-shadow: 0 1px 4px rgba(0, 0, 0, 0.08);
}

/* Resumen */
.resumen {
  display: flex;
  flex-wrap: wrap;
  gap: 16px;
}
.dato {
  display: flex;
  flex-direction: column;
  min-width: 100px;
}
.etiqueta {
  font-size: 0.8rem;
  color: #64748b;
}
.dato strong {
  font-size: 1.3rem;
}
.mostrando {
  width: 100%;
  margin: 0;
  color: #475569;
  font-size: 0.9rem;
}

/* Formulario */
.formulario {
  display: flex;
  flex-direction: column;
  gap: 12px;
}
.campo {
  display: flex;
  flex-direction: column;
  gap: 4px;
}
label {
  font-weight: 600;
  font-size: 0.9rem;
}
input,
select {
  padding: 8px 10px;
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  font-size: 1rem;
}
.error {
  color: #dc2626;
  font-size: 0.85rem;
  margin: 0;
}
.accion {
  display: flex;
  align-items: center;
  gap: 12px;
}
.lugares {
  color: #475569;
  font-size: 0.9rem;
}

/* Botones */
button {
  padding: 7px 12px;
  border: 1px solid #cbd5e1;
  background: #f8fafc;
  border-radius: 8px;
  cursor: pointer;
  font-size: 0.95rem;
}
button:hover:not(:disabled) {
  background: #e2e8f0;
}
button:disabled {
  opacity: 0.45;
  cursor: not-allowed;
}
.btn-principal {
  background: #2563eb;
  border-color: #2563eb;
  color: #fff;
}
.btn-principal:hover:not(:disabled) {
  background: #1d4ed8;
}
.btn-peligro {
  color: #dc2626;
  border-color: #fecaca;
}

/* Filtros */
.fila-filtros {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  margin-bottom: 10px;
}
.fila-filtros input {
  flex: 1;
  min-width: 160px;
}
.botones-estado {
  display: flex;
  gap: 8px;
}
.botones-estado .activo {
  background: #2563eb;
  border-color: #2563eb;
  color: #fff;
}

/* Lista */
.encabezado-lista {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.vacio {
  text-align: center;
  color: #64748b;
  padding: 16px 0;
  margin: 0;
}
.lista {
  list-style: none;
  margin: 0;
  padding: 0;
}
.fila {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 10px 0;
  border-bottom: 1px solid #e2e8f0;
}
.fila:last-child {
  border-bottom: none;
}
.info {
  flex: 1;
  display: flex;
  flex-direction: column;
}
.nombre {
  font-weight: 600;
}
.carrera {
  font-size: 0.85rem;
  color: #64748b;
}
.nota {
  font-weight: 700;
  font-size: 1.1rem;
  min-width: 36px;
  text-align: center;
}
.botones-fila {
  display: flex;
  gap: 6px;
}

/* Colores de calificación */
.nota-verde {
  color: #16a34a;
}
.nota-naranja {
  color: #ea580c;
}
.nota-roja {
  color: #dc2626;
}
</style>
