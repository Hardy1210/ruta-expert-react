# Fase 13 — Accesibilidad WCAG AA / RGAA (Cr2.2)

**Duración estimada:** 3 h · **Bloque:** D

## Por qué esta fase
Otro tercio de la nota. Mucho de esto es HTML bien escrito: puntos "fáciles" si se piensa desde el principio.

## Lo esperado (sección 8 del PDF)
| Punto | Esperado |
|---|---|
| Estructura | `header`, `nav`, `main`; un solo `h1` por vista; jerarquía de títulos lógica |
| Teclado | Todo accesible con Tab, Enter, Espacio, en orden lógico; foco visible |
| Interactivos | `button` y `a` reales, nunca `div` clicables |
| Gauge | `role="progressbar"` + `aria-valuenow/min/max` + etiqueta (o `<progress>`) |
| Filtros | Cada campo con `label` |
| Color | Contraste ≥ 4,5:1; ninguna información solo por el color |
| Animaciones | Desactivadas con `prefers-reduced-motion: reduce` |
| Cambio de vista | `document.title` cambia |
| Imágenes/iconos | `alt` pertinente o `aria-hidden="true"` (los emojis de los badges) |

## Conceptos (checklist)
- [ ] `:focus-visible` (nunca `outline: none` sin reemplazo)
- [ ] Orden del DOM = orden del teclado
- [ ] Contraste: herramienta de DevTools o WebAIM Contrast Checker
- [ ] Árbol de accesibilidad en DevTools
- [ ] Lighthouse (Accesibilidad) y WAVE

## 📖 Documentación oficial
- WCAG 2.1 (referencia rápida): https://www.w3.org/WAI/WCAG21/quickref/
- ARIA Authoring Practices: https://www.w3.org/WAI/ARIA/apg/
- RGAA: https://accessibilite.numerique.gouv.fr/
- :focus-visible: https://developer.mozilla.org/es/docs/Web/CSS/:focus-visible
- prefers-reduced-motion: https://developer.mozilla.org/es/docs/Web/CSS/@media/prefers-reduced-motion

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | Recorrido completo con teclado de las 3 vistas (sin ratón). Anota cada problema y corrígelo. | 🎯 |
| M2 | Estilo `:focus-visible` claro en todos los elementos interactivos. | 🎯 |
| M3 | Contrastes: verifica texto, botones, badges atenuados. | 🎯 |
| M4 | Emojis decorativos `aria-hidden`, textos alternativos. | 🎯 |
| M5 | Lighthouse Accesibilidad en las 3 vistas: apunta a ≥ 90. Anota lo que detecta (servirá para "mejoras posibles"). | 🎯 |

## Criterios de dominio
- [ ] Las 3 vistas se usan solo con teclado
- [ ] Recita los 9 puntos de la tabla sin mirar
