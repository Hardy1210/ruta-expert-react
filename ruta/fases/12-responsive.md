# Fase 12 — Responsive (Cr2.1)

**Duración estimada:** 3 h · **Bloque:** D

## Por qué esta fase
Un tercio de la nota. El corrector prueba las 3 vistas a 4 anchos: "diseño adaptado, no solo encogido".

## Lo esperado (sección 7 del PDF)
| Ancho | Esperado |
|---|---|
| 320 px | Sin scroll horizontal, texto legible sin zoom |
| 375 px | Una columna, navegación plegada o barra inferior, botones ≥ 44 × 44 px |
| 768 px | Cards en 2 columnas |
| 1280 px | Tablero en cuadrícula (gauge y score lado a lado), cards en 3+ columnas |

## Conceptos (checklist)
- [ ] Mobile-first + `@media (min-width: ...)`
- [ ] Grid: `grid-template-columns: repeat(n, 1fr)`, `gap`; `minmax(0, 1fr)` contra el desbordamiento
- [ ] Flexbox para barras y alineaciones; `flex-wrap`
- [ ] Imágenes: `max-width: 100%`; textos largos: `overflow-wrap: anywhere`
- [ ] `min-height` / `min-width: 44px` en los botones
- [ ] Navegación móvil: barra inferior (más simple) o menú plegable con `button` + `aria-expanded`
- [ ] DevTools: modo dispositivo, anchos 320 / 375 / 768 / 1280

## 📖 Documentación oficial
- Grid: https://developer.mozilla.org/es/docs/Web/CSS/CSS_grid_layout
- Flexbox: https://developer.mozilla.org/es/docs/Learn_web_development/Core/CSS_layout/Flexbox
- Media queries: https://developer.mozilla.org/es/docs/Web/CSS/CSS_media_queries/Using_media_queries
- Tamaño del objetivo (WCAG 2.5.5): https://www.w3.org/WAI/WCAG21/Understanding/target-size.html

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | Base mobile-first: 1 columna; nada desborda a 320 px. | 🎯 🔁 KR11 |
| M2 | Cards 2 columnas a 768 px y 3 a 1280 px. | 🎯 |
| M3 | Tablero en cuadrícula en desktop (gauge y score lado a lado). | 🎯 |
| M4 | Navegación móvil (barra inferior o menú plegable accesible). Botones ≥ 44 px. | 🎯 |
| M5 | 2 capturas del tablero (móvil y desktop) en `docs/` para el README. | 🎯 entregable |

## Criterios de dominio
- [ ] KR11 < 8 min
- [ ] Las 3 vistas pasan los 4 anchos
