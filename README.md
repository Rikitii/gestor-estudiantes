# Taller Vue.js: Gestor de estudiantes

Aplicación hecha con Vue 3 (`<script setup>`), sin API. Los datos viven en memoria.

## Cómo ejecutarla

```bash
npm install
npm run dev
```

Luego abre la dirección que muestre la terminal (normalmente http://localhost:5173).

## Estructura

- `src/main.js`: arranca la aplicación.
- `src/App.vue`: importa el componente.
- `src/components/GestorEstudiantes.vue`: toda la solución (Partes 1 a 6).

## Computadas vs. funciones

- Computadas (`computed`): errorNombre, errorCarrera, errorCalificacion, esDuplicado,
  lugaresDisponibles, puedeAgregar, estudiantesFiltrados, total, promedio, aprobados,
  reprobados, mejorEstudiante. Se calculan a partir de otros datos y se cachean.
- Funciones normales: agregarEstudiante, eliminarEstudiante, cambiarNota, borrarTodo
  (son acciones) y claseCalificacion(nota) (necesita recibir un parámetro por fila).
