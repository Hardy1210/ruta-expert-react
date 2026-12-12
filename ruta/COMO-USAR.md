# Ruta React — cómo usarla

Objetivo: el Partiel 1 de React (dashboard Ecoda) ya pasó. Aquí corriges los errores del primer intento (`PRIMER-INTENTO.md`) y aprendes a hacerlo **solo, sin IA, en 4 h**, con solo la doc oficial (react.dev, reactrouter.com, MDN), para afrontar fácilmente el próximo examen o trabajo.

El hilo conductor **es el propio proyecto del examen**: se construye fase a fase en **esta misma carpeta** (el proyecto Vite de la raíz). Después, en los simulacros, lo rehaces desde cero en `practica/simulacros/`.

## Empezar cada sesión

En WebStorm, abre el panel Terminal (en la carpeta `ruta-expert-react`) y lanza:

```
claude
```

Y pega:

```
Retomamos. Lee CLAUDE.md, ruta/00-MAESTRO.md y ruta/PROGRESO.md. Respeta estrictamente las reglas del maestro.
Hoy tengo [X horas]. Dime dónde estoy y dame la siguiente misión.
```

Para trabajar en el proyecto (a partir de la fase 01), dos terminales más:

```
npm run api      # terminal 1: fake API en http://localhost:3001
npm run dev      # terminal 2: el front en http://localhost:5173
```

## Cerrar cada sesión

```
Cerramos la sesión. Te doy mi resumen en 3 frases: [...]. Actualiza ruta/PROGRESO.md.
```

## Contenido

| Archivo | Para qué sirve |
|---|---|
| `CLAUDE.md` (raíz) | Claude Code lo lee solo: retomar la sesión y guardar el avance |
| `ruta/00-MAESTRO.md` | Reglas para Claude, plan, mapa examen → fases |
| `ruta/PROGRESO.md` | Tu estado: fases, misiones, errores corregidos, katas, dudas, sesiones |
| `ruta/PRIMER-INTENTO.md` | Análisis de tu primer intento: aciertos y errores (archivo:línea) |
| `ruta/KATAS.md` | Ejercicios cortos que se repiten hasta salir de memoria |
| `ruta/GLOSARIO.md` | Términos ES / EN (lo rellenas tú) |
| `ruta/fases/01..15` | Una fase por tema: conceptos, doc oficial, misiones, criterios de dominio |
| `src/`, `package.json`… | El proyecto Ecoda (tu código) |
| `README.md` (raíz) | El README entregable del proyecto (lo escribes tú en las fases 02, 06 y 14) |
| `practica/` | `calculs-lab/`, `katas/`, `simulacros/` |
| `sujet/` | El enunciado del examen (`Front-End.pdf`) y `db.json` |

## Leyenda

- 🎯 Directo al examen · 🔁 Práctica constante (kata) · ⭐ Extra (saltar si vas tarde) · 📖 Doc oficial
