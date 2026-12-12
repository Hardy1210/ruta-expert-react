# Fase 07 — Componentes reutilizables con props

**Duración estimada:** 4 h · **Bloque:** C · **Carpeta:** `src/components/`

## Por qué esta fase
Los 5 componentes de la sección 5 son obligatorios y deben **reutilizarse** o configurarse con props. El examen dice que solo se impone la separación, no los nombres.

## Conceptos (checklist)
- [ ] Componente "tonto" (solo muestra lo que recibe) vs página (decide los datos)
- [ ] Props con valor por defecto: `({ actions = [] })`
- [ ] Renderizado condicional: `&&`, ternario, `return` temprano
- [ ] Listas: `map` + `key` estable (el `id`), spread `{...item}`
- [ ] Props de función: `onValidate`, `onRetry`
- [ ] Estado nunca transmitido solo con color: icono o texto

## Orden de construcción (del más simple al más compuesto)
1. **StatusBadge** `({ status })` → "À faire" (por hacer) / "Validé" (validado) / "À retenter" (reintentar), textos impuestos por el PDF, + icono `aria-hidden`
2. **ChallengeCard** `({ title, category, difficulty, points, status, onValidate, onRetry, highlighted })` → usa StatusBadge; botones solo si `status !== "validated"`
3. **ProgressGauge** `({ value, label })` → `role="progressbar"` (o `<progress>`)
4. **ActivityFeed** `({ items })` → lista de acciones, usa StatusBadge; mensaje vacío si no hay nada
5. **BadgeItem** `({ label, description, unlocked, unlockedAt })` → atenuado + texto "Non débloqué" (no desbloqueado)

## 📖 Documentación oficial
- Props: https://react.dev/learn/passing-props-to-a-component
- Renderizado condicional: https://react.dev/learn/conditional-rendering
- Listas: https://react.dev/learn/rendering-lists
- progressbar: https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Roles/progressbar_role

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | StatusBadge con un objeto de etiquetas en `constants/`. Pruébalo con los 3 estados. | 🎯 |
| M2 | ChallengeCard con datos inventados; los botones aparecen o no según el estado. Son `<button>`, nunca `div`. | 🎯 |
| M3 | ProgressGauge: barra animada sobria + atributos ARIA + `prefers-reduced-motion`. | 🎯 🔁 KR9 |
| M4 | ActivityFeed con `map` + `key` y estado vacío. | 🎯 🔁 KR4 |
| M5 | BadgeItem: atenuado **y** texto "no desbloqueado"; fecha en formato dd/mm/aaaa si está desbloqueado. | 🎯 |
| M6 | Para cada componente, explica en voz alta: qué props recibe, quién se las pasa, quién lo importa. | 🎯 |

## Criterios de dominio
- [ ] KR4 < 8 min, KR9 < 8 min
- [ ] Explica el recorrido de los datos de ChallengeCard, desde la API hasta la pantalla
