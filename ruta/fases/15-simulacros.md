# Fase 15 — Simulacros del parcial (sin IA)

**Duración estimada:** 12 h (3 simulacros) · **Bloque:** E · **Carpeta:** `practica/simulacros/`

## Por qué esta fase
Saberlo hacer con tiempo ilimitado no basta: hay que hacerlo **en 4 h, sin IA, solo con la doc oficial**, y entregar un ZIP completo.

## Reglas del simulacro (Claude: OBLIGATORIAS)
- Claude **no ayuda en absoluto**: da la hora de inicio, avisa a 1 h / 2 h / 2 h 45 / 3 h 30 si el alumno lo pide, y corrige **al final**.
- **IA de WebStorm desactivada** (AI Assistant, completado de línea completa por IA) y sin extensiones de IA. Solo doc oficial: react.dev, reactrouter.com, vite.dev, MDN, W3C/WAI, RGAA.
- Proyecto **desde cero** en `simulacros/sim-N/`, sin copiar el proyecto de la raíz.
- Si se bloquea > 20 min: lo anota en el README y pasa a otra cosa (consejo del PDF).

## Plan de tiempo (sección 4 del PDF)
| Tiempo | Tarea | Terminado cuando |
|---|---|---|
| 0:00–0:20 | API, proyecto, router | 3 rutas con título, la API responde |
| 0:20–1:00 | `api/` + Context (usuario actual) | El selector Léa / Karim recarga los datos |
| 1:00–2:00 | Tablero y sus componentes | Karim: 115, racha 7 |
| 2:00–2:45 | Retos, badges, validación simulada | Validar actualiza score, racha y gauge |
| 2:45–3:30 | Responsive + accesibilidad | Todo con teclado, sin scroll a 320 px |
| 3:30–4:00 | Lighthouse/WAVE, README, ZIP | Checklist marcada |

**Estrategia**: asegurar primero los puntos fáciles (rutas, HTML semántico, responsive, foco, informes). El PDF lo dice: "tres vistas simples y accesibles valen más que una sola vista muy cuidada".

## Los 3 simulacros
| # | Tipo | Duración | Ayuda |
|---|---|---|---|
| S1 | Guiado: con tus notas personales | 4 h (+1 h si hace falta) | Doc oficial + notas |
| S2 | Real | 4 h estrictas | Solo doc oficial |
| S3 | Real + entrega completa | 4 h estrictas | Solo doc oficial |

## Corrección post-simulacro (Claude)
1. Corrige con la grille oficial: Cr2.1, Cr2.2, Cr2.3, cada uno 0 / 2 / 3 / 5, con justificación.
2. Verifica los valores de control y los 3 escenarios de validación.
3. Verifica la checklist de la sección 13 del PDF.
4. Los 3 errores que más tiempo costaron → katas débiles en `PROGRESO.md`.
5. Tiempo real por bloque → ajustar el plan.

## Criterios de "listo para el examen"
- [ ] S2 o S3 completo en 4 h con ≥ 90 % de la checklist
- [ ] KR2, KR3, KR5 por debajo de su tiempo objetivo
- [ ] Sabe explicar cada línea de su código (el vigilante puede preguntar)
