# Fase 03 — Esqueleto: layout, rutas y componentes vacíos

**Duración estimada:** 3 h · **Bloque:** A

## Por qué esta fase
Un esqueleto que navega ya da puntos (router real, estructura semántica) y te da un mapa para el resto. El examen penaliza la "navegación simulada con un `if`": la URL tiene que cambiar y el botón atrás tiene que funcionar.

## Conceptos (checklist)
- [ ] JSX: una sola raíz, `className`, expresiones `{}`
- [ ] Componente = función que devuelve JSX; `export default` vs export con nombre
- [ ] **Props**: parámetros desestructurados `({ title, points })`; `children`
- [ ] `BrowserRouter`, `Routes`, `Route`, ruta `*` (404)
- [ ] `NavLink` (clase activa automática) vs `Link` vs `<a>`
- [ ] Layout semántico: `header`, `nav` > `ul` > `li`, `main`, un solo `h1` por vista (¡dentro de la página, no en el header!)
- [ ] `document.title` por vista con `useEffect`
- [ ] Enlace de salto ("ir al contenido") → `id` idéntico en `main`

## Teoría clave (Claude: ≤5 líneas)
- El router elige **qué página** mostrar según la URL; el layout (header + nav) queda fijo alrededor.
- Un componente vacío con sus props ya declaradas es un "contrato": sabes qué va a recibir antes de rellenarlo. Conexión: fase 07.

## 📖 Documentación oficial
- Componentes: https://react.dev/learn/your-first-component
- Props: https://react.dev/learn/passing-props-to-a-component
- Routing: https://reactrouter.com/start/declarative/routing
- Navegación / NavLink: https://reactrouter.com/start/declarative/navigating
- Elementos semánticos: https://developer.mozilla.org/es/docs/Web/HTML/Element

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | Páginas `DashboardPage`, `ChallengesPage`, `BadgesPage`, `NotFoundPage`, cada una con su `h1`. Rutas `/`, `/defis`, `/badges`, `*`. | 🎯 🔁 KR1 |
| M2 | `Header` con `nav` > `ul` > `li` > `NavLink`. Verifica la clase `active` en DevTools y dale un estilo visible. | 🎯 |
| M3 | `main` con `id` + enlace de salto. Pruébalo con Tab. | 🎯 a11y |
| M4 | `document.title` distinto en cada vista. | 🎯 a11y |
| M5 | 404 con mensaje y `Link` hacia el tablero. | 🎯 |
| M6 | Crea **vacíos** `ChallengeCard`, `ProgressGauge`, `StatusBadge`, `BadgeItem`, `ActivityFeed`, `SelectUser`, con sus props desestructuradas (lista de la sección 5 del PDF). Cada uno muestra sus props en bruto. | 🎯 |
| M7 | Llama a cada componente desde una página con **props inventadas** (datos falsos a mano). Explica el recorrido de cada prop. | 🔁 KR4 |

## Errores típicos
- `h1` en el header → varios `h1` por vista
- `<li>` sin `<ul>`
- Ruta `*` mal escrita → la 404 no aparece

## Criterios de dominio
- [ ] KR1 en < 10 min
- [ ] Explica la diferencia `Link` / `NavLink` / `<a>`
- [ ] Explica qué recibe cada componente vacío y quién lo importa
