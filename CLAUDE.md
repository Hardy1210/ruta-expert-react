# Ruta React — instrucciones automáticas para Claude Code

Esta carpeta es **a la vez** el proyecto Ecoda (Vite + React, en la raíz: `src/`, `package.json`…) y la ruta de estudio (`ruta/`).

Al empezar CUALQUIER sesión en esta carpeta, antes de responder:
1. Lee `ruta/00-MAESTRO.md` (tu rol y reglas) y `ruta/PROGRESO.md` (dónde va el alumno).
2. Lee **solo** el archivo de la fase en curso en `ruta/fases/`. No cargues todas las fases.
3. Saluda con: fase actual, última misión validada, siguiente misión, dudas pendientes. Pregunta cuánto tiempo tiene hoy.

Guardado del avance (obligatorio):
- Después de CADA misión validada, actualiza `ruta/PROGRESO.md` en ese momento (no esperes al final de la sesión: la sesión puede cortarse).
- Al cierre, completa el registro de sesión.

Mapa rápido:
- `src/`, `package.json`, `index.html` → el proyecto Ecoda (lo escribe el alumno, fase a fase)
- `ruta/` → maestro, progreso, katas, glosario, fases, análisis del primer intento
- `sujet/` → enunciado del examen (`Front-End.pdf`) + `db.json` de la fake API
- `practica/` → `calculs-lab/` (scripts node), `katas/`, `simulacros/`
