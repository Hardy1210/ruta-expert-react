# Fase 09 — Validación simulada de un reto

**Duración estimada:** 3 h · **Bloque:** C

## Por qué esta fase
La API es de solo lectura: la validación se hace **en el estado del front**, sin POST (trampa del examen). Tras validar, el estado de la card, el score, la racha, el feed y (si corresponde) la gauge se actualizan sin recargar.

## Reglas (sección 6 del PDF)
- Botón "he cumplido el reto" → `validated` · botón "reintentar mañana" → `to_retry`
- Gauge: +10 % solo si el reto pertenece al objetivo seguido, con un máximo de 100 %
- Un reto validado ya no muestra el botón de validación
- Score anunciado a los lectores de pantalla: `aria-live="polite"`
- Al recargar, todo vuelve al estado inicial (es normal)

## Conceptos (checklist)
- [ ] Inmutabilidad: `setActions(prev => prev.map(a => a.id === id ? { ...a, status: "validated", validatedAt: ... } : a))`
- [ ] Actualizador funcional `prev =>`
- [ ] Gauge: ¿guardar un "bonus" local o calcularlo? (justificar; no duplicar datos)
- [ ] `aria-live` en el contenedor del score (presente desde el inicio)

## 📖 Documentación oficial
- Actualizar arrays en el estado: https://react.dev/learn/updating-arrays-in-state
- Actualizar objetos: https://react.dev/learn/updating-objects-in-state
- aria-live: https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Attributes/aria-live

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | KR8 en katas: cambiar un estado con `map` + spread, sin mutación. | 🔁 KR8 |
| M2 | `validateChallenge(actionId)` y `retryChallenge(actionId)` en el contexto. ChallengeCard los recibe como `onValidate` / `onRetry`. | 🎯 |
| M3 | Gauge +10 % según el objetivo, con máximo 100. | 🎯 |
| M4 | `aria-live="polite"` en el score. Pruébalo con el lector de pantalla de Windows (Narrador) o mira el árbol de accesibilidad en DevTools. | 🎯 |
| M5 | Los 3 escenarios de control: Léa → 10 / 1 / 10 % / ≈ 1 kg · Karim → 125 / 8 / 65 % · "reintentar" → nada más cambia. | 🎯 |

## Errores típicos
- `actions.push(...)` o `action.status = ...` → React no vuelve a renderizar
- Validar con un POST a json-server → datos incoherentes (trampa)

## Criterios de dominio
- [ ] Los 3 escenarios dan exactamente los valores esperados
- [ ] KR8 < 8 min
