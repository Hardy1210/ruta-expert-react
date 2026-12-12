# Fase 02 — Arquitectura de carpetas y responsabilidades

**Duración estimada:** 1 h · **Bloque:** A

## Por qué esta fase
El criterio Cr2.3 evalúa la **estructuración**, y el README debe incluir una arborescencia comentada (rol de cada carpeta). Decidir la estructura **antes** de codificar evita el "componente gigante", que es una de las trampas del examen.

## Conceptos (checklist)
- [ ] Una carpeta = una responsabilidad
- [ ] `src/api/` → hablar con el servidor (fetch). Nada de JSX.
- [ ] `src/utils/` → cálculos puros (score, racha…). Nada de React.
- [ ] `src/constants/` → `TODAY`, URL de la API, etiquetas de los estados
- [ ] `src/context/` → estado global (usuario actual, acciones)
- [ ] `src/components/` → piezas reutilizables (card, gauge, badge…)
- [ ] `src/pages/` → una por ruta; ensambla componentes
- [ ] Página vs componente: la página "sabe" qué datos mostrar; el componente solo muestra lo que recibe

## Teoría clave (Claude: ≤5 líneas)
- Separar facilita encontrar un error: un cálculo falso está en `utils/`, un dato que no llega está en `api/` o `context/`, un problema de presentación está en `components/`.
- Conexión: la sección "gestion de l'état" del README (fase 14) explica justamente qué vive dónde y por qué.

## 📖 Documentación oficial
- Thinking in React: https://react.dev/learn/thinking-in-react
- Estructura (no hay una oficial impuesta): https://react.dev/learn/importing-and-exporting-components

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | Lee la sección 5 del enunciado (`sujet/`). Haz en papel (o en `notas-arquitectura.md`) el árbol de componentes de las 3 vistas: qué componente va dentro de cuál. | 🎯 |
| M2 | Al lado de cada componente, escribe qué datos necesita. Marca los datos que usan **varias** vistas: esos irán al estado global. | 🎯 |
| M3 | Crea las carpetas. En `constants/` crea `TODAY`, `API_URL` y el objeto de etiquetas de estado (`proposed` → "À faire" = por hacer, etc.; textos impuestos por el PDF). | 🎯 |
| M4 | Empieza el README: sección "árbol de carpetas" con el rol de cada carpeta en una línea. | 🎯 entregable |

## Criterios de dominio
- [ ] Explica la diferencia entre página y componente
- [ ] Sabe decir, para cualquier dato del examen, en qué carpeta se calcula o se guarda
