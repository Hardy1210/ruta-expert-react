# Fase 05 — Capa de acceso a datos (fetch, async, useEffect)

**Duración estimada:** 3 h · **Bloque:** B · **Carpeta:** `src/api/`

## Por qué esta fase
El examen pide "un módulo o servicio por recurso" y señala como trampa "pedir los datos en cada componente" (peticiones duplicadas, estados incoherentes). Los fetch se centralizan en `api/` y los lanza un solo lugar (fase 06).

## Conceptos (checklist)
- [ ] `fetch` devuelve una Promise; `await response.json()`
- [ ] `response.ok`: un 404 **no** lanza error por sí solo → hay que comprobarlo
- [ ] `async/await` + `try/catch`
- [ ] `Promise.all` para cargar varios recursos en paralelo
- [ ] Query string: `?userId=2`
- [ ] `useEffect` para cargar datos: dependencias `[userId]`, limpieza (`AbortController` o flag `ignore`)
- [ ] Por qué StrictMode lanza el efecto dos veces en desarrollo

## Teoría clave (Claude: ≤5 líneas)
- `api/` sabe **cómo** pedir los datos; el contexto (fase 06) sabe **cuándo**. Los componentes no hacen fetch.
- Conexión: los estados de carga y error de la fase 11 salen de aquí.

## 📖 Documentación oficial
- Fetch: https://developer.mozilla.org/es/docs/Web/API/Fetch_API/Using_Fetch
- Promise.all: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Promise/all
- useEffect y fetch: https://react.dev/reference/react/useEffect#fetching-data-with-effects
- json-server (filtros): https://github.com/typicode/json-server#readme

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | `api/client.js`: `getJSON(path)` que lanza un error si `!response.ok`. | 🎯 🔁 KR7 |
| M2 | Una función por recurso: `getUsers`, `getChallenges`, `getGoals`, `getBadges`, `getUserGoals(userId)`, `getUserActions(userId)`, `getUserBadges(userId)`. | 🎯 |
| M3 | `loadUserData(userId)` con `Promise.all` → un objeto `{ userGoal, actions, userBadges }`. | 🎯 |
| M4 | Prueba en una página temporal con `useEffect` + `console.log`. Apaga la API y mira el error. | |
| M5 | Explica por qué el efecto tiene `[userId]` como dependencia y qué pasa si lo olvidas. | |

## Errores típicos
- `localhost3001` (falta `:`) → `Failed to fetch`
- Olvidar `await` → `Promise { <pending> }`
- Un fetch por componente → peticiones duplicadas

## Criterios de dominio
- [ ] KR7 en < 10 min
- [ ] Explica `response.ok` y `Promise.all`
