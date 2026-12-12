# Fase 01 — Configuración del entorno y del proyecto

**Duración estimada:** 2 h · **Bloque:** A · **Carpeta:** raíz del proyecto (este proyecto Vite ya existe)

## Por qué esta fase
Los primeros 20 minutos del examen son: lanzar la API, crear el proyecto, instalar el router. Si eso no sale en automático, pierdes tiempo y nervios desde el principio.

## Conceptos (checklist)
- [ ] Qué es Vite (servidor de desarrollo + build) y por qué `npm create vite@latest`
- [ ] `package.json`: `dependencies` vs `devDependencies`, `scripts` (`dev`, `build`, `preview`)
- [ ] `node_modules` y `package-lock.json`: ¿se suben a Git? ¿van en el ZIP?
- [ ] json-server: un servidor falso que sirve `db.json`; dos terminales (API + front)
- [ ] Script propio en `package.json`: `"api": "json-server db.json --port 3001"`
- [ ] Dos terminales en WebStorm (pestañas del panel Terminal): una para `npm run api`, otra para `npm run dev`
- [ ] Git: `init`, `add`, `commit`, `.gitignore`

## Teoría clave (Claude: ≤5 líneas)
- El front (Vite, puerto 5173) y la API (json-server, puerto 3001) son **dos programas distintos**: dos terminales. El front pide datos a la API con `fetch`.
- `npm run api` solo ejecuta lo que está escrito en `scripts.api`. Conexión: el corrector debe poder lanzar tu proyecto con las instrucciones del README (fase 14).

## 📖 Documentación oficial
- Vite: https://vite.dev/guide/
- React Router (instalación): https://reactrouter.com/start/declarative/installation
- json-server: https://github.com/typicode/json-server#readme
- npm scripts: https://docs.npmjs.com/cli/using-npm/scripts

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | El proyecto Vite ya está creado en la raíz. Recorre cada archivo (`index.html`, `package.json`, `vite.config.js`, `eslint.config.js`, `src/`) y explica para qué sirve. `npm run dev` → la página se abre en el navegador. Rehacer la creación desde cero (`npm create vite@latest`) se practica en la kata KR1. | 🎯 |
| M2 | Copia `sujet/db.json` en la raíz del proyecto (al lado de `package.json`). Instala json-server como devDependency. Añade el script `api`. Abre `http://localhost:3001/users` y `.../challengeActions?userId=2` en el navegador. | 🎯 |
| M3 | Instala React Router. Explica qué es una dependencia y por qué el router no es una devDependency. | 🎯 |
| M4 | Limpia la plantilla de Vite (App, CSS, logos). Explica qué archivo es el punto de entrada (`main.jsx`) y qué hace `createRoot`. | |
| M5 | Git: `.gitignore` (verifica `node_modules`), primer commit, push a tu repo de GitHub. | |

## Errores típicos
- Lanzar `npm` desde la carpeta equivocada (`ENOENT package.json`)
- Olvidar arrancar la API → `Failed to fetch`
- Lanzar `npm run api` dentro de `sujet/` o `src/` en vez de la raíz
- Puerto ocupado (`EADDRINUSE`): ya hay otra API o otro Vite lanzado en otra terminal
- json-server 0.17 vs 1.x: las opciones cambian (`--watch` ya no hace falta en 1.x) → `npx json-server --help`

## Criterios de dominio
- [ ] Monta API + front en < 10 min sin mirar
- [ ] Explica para qué sirve cada script del `package.json`
