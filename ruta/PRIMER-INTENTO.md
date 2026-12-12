# PRIMER INTENTO — análisis del Partiel 1 (repo `evaluation-react`)

> Repo GitHub: `Hardy1210/evaluation-react` · copia local: `C:\Users\harv2\WebstormProjects\ecole\evaluation-react` (commit `33b0ea4`).
> Análisis hecho el 2026-12-12. Claude: no hace falta releer el repo, todo está aquí. Seguimiento de las correcciones en `PROGRESO.md > Errores del primer intento corregidos`.

## Lo que exigía el examen (resumen)
3 vistas con router real (`/`, `/defis`, `/badges`) + 404 · selector Léa/Karim · 5 componentes reutilizables · cálculos impuestos con `TODAY = "2026-07-30"` (Karim: 115 / racha 7 / 65 % / "environ 11,5 kg de CO₂ évités" = "aprox. 11,5 kg de CO₂ evitados") · validación simulada en el estado del front · 4 estados (carga/error/vacío/lleno) · responsive 320/375/768/1280 · WCAG AA · Lighthouse + README + ZIP. **2/3 de la nota = responsive + accesibilidad.**

## Lo que estaba bien ✅
- Router real: `BrowserRouter` + `Routes` + `NavLink` + ruta `*`.
- `hooks/useApi.js` sólido: `response.ok`, `try/catch/finally`, `AbortController` en la limpieza del efecto.
- Select controlado con `label htmlFor`.
- `map` + `key` + spread `{...c}` en `ChallengList`.
- Separación `components/` / `pages/` / `hooks/`; CSS mobile-first; idea del enlace de salto.

## Errores (archivo:línea)

| # | Lugar | Error | Consecuencia |
|---|---|---|---|
| E1 | `App.jsx:13` | `http://localhost3001/users` (falta `:`) | `Failed to fetch` |
| E2 | `App.jsx:15` vs `:17` | `usersId` usado antes de su `useState` | `Cannot access 'usersId' before initialization` → pantalla blanca |
| E3 | `App.jsx:15` + `SelectUser.jsx:9` | `u.id === usersId`: número vs `e.target.value` (string) | `find` → `undefined` siempre |
| E4 | `App.jsx:21` vs `:30` | `href="#contenu"` ≠ `id="contenue"`; contenido en `<div>`, no `<main>` | enlace de salto roto, sin landmark principal |
| E5 | `Header.jsx:12` | `h1` (logo) en el header | 2 `h1` por vista |
| E6 | `Header.jsx:13` | `role="navigation-principal"` | rol ARIA inexistente (`<nav>` ya tiene su rol) |
| E7 | `Header.jsx:14-24` | `<li>` directamente en `<nav>`, sin `<ul>` | HTML inválido |
| E8 | `Header.css:40` (+ `:34-39`) | `a:active` en vez de `.active` (clase que pone NavLink); selector `a` global | la vista activa no se ve |
| E9 | `CardUser.jsx:1` | prop `createdAdt` (el campo es `createdAt`) | la fecha no aparece |
| E10 | `ChallengePage.jsx:6` | fetch en la página con `useApi` | trampa del PDF: "récupérer les données dans chaque composant" (pedir los datos en cada componente) |
| E11 | `ChallengList.css:7` | `min-width: 769px` → 3 columnas | a 768 px 1 columna; pedía 2 a 768 y 3 a 1280 |
| E12 | `src/rapports/`, `README.md` | informe dentro de `src/`; README sin secciones, cita stackoverflow/w3schools | entregables incompletos; fuentes no permitidas |
| E13 | todo el proyecto | sin `TODAY`, sin `utils/`, sin contexto, tablero y badges vacíos, `ChallengeCard` sin estado/categoría/botones, gauge sin props ni ARIA, sin `document.title`, `loading`/`error` de `useApi` nunca mostrados | la mayoría de los criterios sin cubrir |

## JavaScript que faltaba (y dónde se trabaja)
- Selector: `Number(e.target.value)` + `find` → fase 06
- Score: `filter` + `find` + `reduce(…, 0)` → fase 04
- Racha: fechas string, `Set`, víspera en UTC con `toISOString().slice(0, 10)`, `while` → fase 04
- Feed: `[...arr].sort(localeCompare).slice(0, 5)` → fase 04
- Badges: `map` + `find` → `{ ...badge, unlocked }` → fase 04
- Validación: `map` + spread inmutable, actualizador `prev =>` → fase 09
- Filtros: `filter` con `&&`, `""` = todos → fase 10
- Estado global: `createContext` / `useContext` → fase 06
- Formato: `toLocaleString("fr-FR")` → fase 04
