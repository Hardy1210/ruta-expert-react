# Fase 08 — Vista Tablero

**Duración estimada:** 3 h · **Bloque:** C · **Ruta:** `/`

## Por qué esta fase
Es la vista más cargada y la que lleva los valores de control. En el examen, el hito de 1:00–2:00 es: "se muestran los valores de control de Karim".

## Contenido obligatorio
Saludo ("Bonjour Karim" = "Hola Karim") · reto del día con su estado y sus acciones · gauge del objetivo seguido · score total + racha · impacto estimado (palabra "environ" o "estimation" = "aproximadamente"/"estimación", obligatoria) · feed de las 5 últimas acciones.

## Conceptos (checklist)
- [ ] La página lee el contexto y **calcula** con `utils/` (nada de lógica dentro de los componentes)
- [ ] Unir acción + reto (título, puntos, categoría) para pasarlo a ChallengeCard y ActivityFeed
- [ ] Jerarquía de títulos: `h1` de la vista, `h2` por bloque
- [ ] `<section aria-labelledby>` para cada bloque

## 📖 Documentación oficial
- Thinking in React (paso 3–4: estado mínimo y dónde vive): https://react.dev/learn/thinking-in-react
- Estructura de títulos: https://www.w3.org/WAI/tutorials/page-structure/headings/

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | Saludo + score + racha + impacto con las funciones de `utils/`. Karim: 115 / 7 / ≈ 11,5 kg. | 🎯 |
| M2 | Gauge con `progressPercent` del `userGoal` y la etiqueta del objetivo. Karim: 65 %. | 🎯 |
| M3 | Reto del día en ChallengeCard (acción de `TODAY` + su reto). | 🎯 |
| M4 | ActivityFeed con las 5 últimas acciones (defi 9 primero). | 🎯 |
| M5 | Cambia a Léa: comprueba que nada se rompe (0 puntos, feed casi vacío). Los mensajes de ánimo llegan en la fase 11. | 🎯 |
| M6 | Rellena la tabla "Valores de control" de `PROGRESO.md`. | |

## Criterios de dominio
- [ ] Los 5 valores de control de Karim aparecen
- [ ] Explica dónde se calcula cada valor y por qué no se guarda
