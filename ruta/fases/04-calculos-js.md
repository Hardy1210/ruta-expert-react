# Fase 04 — Cálculos en JavaScript puro (antes de React)

**Duración estimada:** 5 h · **Bloque:** B · **Carpeta:** `practica/calculs-lab/` y luego `src/utils/`

## Por qué esta fase
Ver también la tabla "JavaScript necesario para cada problema del examen" en `00-MAESTRO.md` (sección 6 bis).

Las reglas de cálculo son **impuestas** y verificadas con valores de control. Es donde más tiempo se pierde si mezclas lógica y React. Aquí lo separas: primero JS puro con `node`, luego lo importas en React.

## Conceptos (checklist)
- [ ] `map`, `filter`, `find`, `some`, `reduce` (¡con valor inicial!), `sort` (con comparador), `slice`
- [ ] Copiar antes de ordenar: `[...arr].sort(...)` (`sort` modifica el original)
- [ ] Desestructuración y spread de objetos
- [ ] "Join" entre dos arrays: para cada acción, `find` del reto correspondiente → sus `points`
- [ ] Fechas como **strings** `"YYYY-MM-DD"`: comparación y orden alfabético = orden cronológico
- [ ] La víspera de una fecha: `new Date(date + "T00:00:00Z")`, `setUTCDate(getUTCDate() - 1)`, `toISOString().slice(0, 10)` (no es "hoy": es aritmética sobre una fecha dada)
- [ ] `Set` para fechas únicas
- [ ] Redondeo a 0,1 y formato francés: `toLocaleString("fr-FR", { maximumFractionDigits: 1 })`
- [ ] Función pura: mismas entradas → misma salida, sin efectos

## Reglas del examen (sección 6 del PDF)
- **Score** = suma de los `points` de los retos de las acciones `validated` → Karim 115
- **Racha** = días consecutivos con al menos una `validated`, contando hacia atrás desde `TODAY`; si no hay nada validado en `TODAY`, empezar por la víspera → Karim 7
- **Gauge** = `progressPercent` del objetivo seguido (`userGoals`) → Karim 65
- **Impacto** = score × 0,1 kg, redondeado a 0,1 → "environ 11,5 kg de CO₂ évités" (≈ 11,5 kg evitados; la palabra "environ" = "aproximadamente" es obligatoria)
- **Feed** = acciones por `actionDate` descendente, las 5 primeras → defi 9 (30/07) primero
- **Reto del día** = la acción con `actionDate === TODAY`

## Teoría clave (Claude: ≤5 líneas)
- No guardas el score: lo **calculas** a partir de las acciones. Si una acción cambia (fase 09), score, racha, impacto y feed se recalculan solos. Eso es "no duplicar datos" (Cr2.3).
- Conexión: fase 06 (estado = solo las acciones), fase 09 (validación).

## 📖 Documentación oficial
- Array: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array
- reduce: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/reduce
- sort: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array/sort
- Date: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Date
- toLocaleString: https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Number/toLocaleString

## Misiones

| # | Misión | Marca |
|---|---|---|
| M0 | Repaso exprés de JS con `db.json`: `map`, `filter`, `find`, `reduce`, desestructuración, spread, `?.`. 10 ejercicios cortos propuestos por Claude. Saltar si el alumno los resuelve sin ayuda. | 🔁 |
| M1 | Script `node` que lee `db.json` (`import data from "./db.json" with { type: "json" }` o `fs`) y muestra las acciones de Karim. | |
| M2 | `getTodayAction(actions)`: la acción de `TODAY`. | 🎯 |
| M3 | `computeScore(actions, challenges)` → 115. Primero con `for...of`, después con `filter` + `reduce`. | 🎯 🔁 KR2 |
| M4 | `getPreviousDay("2026-07-30")` → `"2026-07-29"`. Prueba fin de mes: `"2026-08-01"`. | 🎯 |
| M5 | `computeStreak(actions)` → Karim 7, Léa 0. Pseudocódigo en papel **antes** de codificar. | 🎯 la más difícil |
| M6 | `computeImpact(score)` → "11,5". `getRecentActivity(actions, 5)` → defi 9 primero. | 🎯 |
| M7 | `getBadgesWithStatus(badges, userBadges)` → 8 objetos con `unlocked` y `unlockedAt`. | 🎯 |
| M8 | `console.assert` para cada valor de control (también Léa). Luego mueve las funciones a `src/utils/calculs.js` con `export`. | 🎯 |

## Errores típicos
- `reduce` sin valor inicial → falla con un array vacío (Léa)
- `sort` sin copia → desordena el estado original
- `find` que devuelve `undefined` → `Cannot read properties of undefined`
- Usar `new Date()` (fecha real) → racha 0

## Criterios de dominio
- [ ] KR2 en < 15 min sin mirar
- [ ] Explica la racha en voz alta con el ejemplo de Karim
- [ ] Todos los `console.assert` pasan
