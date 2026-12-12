# Fase 10 — Vistas Mis retos y Mis badges

**Duración estimada:** 3 h · **Bloque:** C · **Rutas:** `/defis`, `/badges`

## Por qué esta fase
Reutilizas ChallengeCard y BadgeItem (eso es lo que mide Cr2.3) y añades formularios controlados (filtros), que también pide el examen.

## Contenido obligatorio
- `/defis`: los 12 retos en cards, filtrables por objetivo y por dificultad, con el reto del día destacado
- `/badges`: los 8 badges; desbloqueados con su fecha, los demás atenuados **y** con el texto "Non débloqué" ("no desbloqueado")

## Conceptos (checklist)
- [ ] Filtros = estado **local** de la página (solo esta vista los usa)
- [ ] Lista filtrada **calculada** a partir de los filtros (no un segundo estado)
- [ ] `label` + `htmlFor` / `id` para cada `select`
- [ ] Opción "todos" con `value=""`
- [ ] El estado de cada reto en el catálogo: ¿tiene una acción del usuario?

## 📖 Documentación oficial
- Select: https://react.dev/reference/react-dom/components/select
- Evitar estado redundante: https://react.dev/learn/choosing-the-state-structure#avoid-redundant-state
- Etiquetas de formulario: https://www.w3.org/WAI/tutorials/forms/labels/

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | `/defis`: 12 ChallengeCard reutilizando el componente de la fase 07. | 🎯 |
| M2 | Filtro por objetivo y por dificultad, cada uno con `label`. Combinables. | 🎯 🔁 KR6 |
| M3 | Reto del día destacado (prop `highlighted` + texto, no solo color). | 🎯 |
| M4 | `/badges`: 8 BadgeItem con `getBadgesWithStatus`. Léa: 8 bloqueados (estado vacío cuidado). Karim: 4 de 8. | 🎯 |
| M5 | Explica por qué los filtros no están en el contexto. | |

## Criterios de dominio
- [ ] KR6 < 12 min
- [ ] Sabe decir qué estado es local y cuál global, y por qué
