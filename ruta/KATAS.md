# KATAS — práctica constante 🔁

> Ejercicio corto que se **repite** hasta salir de memoria, rápido y sin mirar.
> **Regla**: cada intento en una carpeta nueva (`practica/katas/krN-intentoX/`), cronometrado, sin copiar intentos anteriores. Solo doc oficial.
> Claude: propone 1 kata al inicio de cada sesión; prioriza las marcadas "débil" en `PROGRESO.md`.

| # | Kata | Desbloqueada en | Frecuencia | Objetivo |
|---|---|---|---|---|
| KR10 | Leer un error | Fase 01 | cada error | — |
| KR1 | Proyecto Vite + router | Fase 03 | 2×/semana | < 10 min |
| KR2 | Arrays sobre datos Ecoda | Fase 04 | 3×/semana | < 15 min |
| KR7 | Fetch con carga y error | Fase 05 | 2×/semana | < 10 min |
| KR3 | Select + estado elevado | Fase 06 | 2×/semana | < 10 min |
| KR5 | Context + Provider + hook | Fase 06 | 2×/semana | < 12 min |
| KR4 | Lista + card | Fase 07 | 2×/semana | < 8 min |
| KR9 | Gauge accesible | Fase 07 | 1×/semana | < 8 min |
| KR8 | Actualización inmutable | Fase 09 | 2×/semana | < 8 min |
| KR6 | Filtros controlados | Fase 10 | 2×/semana | < 12 min |
| KR11 | Grid responsive 1/2/3 | Fase 12 | 1×/semana | < 8 min |

---

## KR10 — Leer un error
Antes de tocar el código, escribe en 3 líneas: **tipo** (TypeError, ReferenceError, error de React en consola, 404 de la API…), **dónde** (archivo:línea que es TUYO), **hipótesis**. Luego verifica.
Errores típicos de React: `Cannot read properties of undefined (reading 'map')` · `Cannot access 'x' before initialization` · `Each child in a list should have a unique "key" prop` · `Failed to fetch`.

## KR1 — Proyecto Vite + router
`npm create vite@latest` → React JS → instalar `react-router` → `BrowserRouter` → 3 rutas + `*` → `NavLink` → la URL cambia y el botón atrás funciona.
📖 https://vite.dev/guide/ · https://reactrouter.com/start/declarative/routing

## KR2 — Arrays sobre datos Ecoda
Con `db.json` en un script `node`: (1) score de Karim con `filter` + `find` + `reduce` = 115; (2) feed de 5 acciones, de la más reciente a la más antigua; (3) racha desde `TODAY` = 7; (4) lista de badges con `unlocked: true/false` y fecha.
📖 https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array

## KR3 — Select + estado elevado
`App` guarda `selectedId` con `useState`; `<SelectUser users selectedId onChange>` es un select controlado; `App` calcula `currentUser` con `find` (¡cuidado: número contra string!) y lo pasa a una `UserCard`.
📖 https://react.dev/learn/sharing-state-between-components · https://react.dev/reference/react-dom/components/select

## KR4 — Lista + card
`List` recibe un array → `map` → `<Card key={item.id} {...item} />`; `Card` desestructura sus props. Explica en voz alta de dónde viene cada prop.
📖 https://react.dev/learn/rendering-lists · https://react.dev/learn/passing-props-to-a-component

## KR5 — Context + Provider + hook
`createContext` → `UserProvider` con el estado → hook `useUser()` → leerlo en 2 componentes que no son padre-hijo.
📖 https://react.dev/learn/passing-data-deeply-with-context

## KR6 — Filtros controlados
Dos `<select>` (objetivo, dificultad), cada uno con su `label`, estado en la página, lista filtrada calculada (no guardada en otro estado), opción "todos" (`value=""`).
📖 https://react.dev/reference/react-dom/components/select

## KR7 — Fetch con carga y error
Función `getJSON(url)` con `response.ok`; componente con `loading` / `error` / datos; prueba con la API apagada: mensaje claro, sin pantalla blanca.
📖 https://developer.mozilla.org/es/docs/Web/API/Fetch_API/Using_Fetch · https://react.dev/reference/react/useEffect

## KR8 — Actualización inmutable
Array de acciones en un estado: cambia el `status` de una acción con `map` + spread (sin `push` ni mutación); añade una acción con `[...prev, nueva]`.
📖 https://react.dev/learn/updating-arrays-in-state

## KR9 — Gauge accesible
`<ProgressGauge value label />` con `role="progressbar"`, `aria-valuenow/min/max`, `aria-label`, animación CSS desactivada con `prefers-reduced-motion: reduce`.
📖 https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Roles/progressbar_role

## KR11 — Grid responsive 1/2/3
Mobile-first: 1 columna; 2 a partir de 768 px; 3 a partir de 1280 px; sin scroll horizontal a 320 px; imágenes `max-width: 100%`; botones de al menos 44 × 44 px.
📖 https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout
