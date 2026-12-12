# Fase 14 — Entregables: informes, README, ZIP

**Duración estimada:** 2 h · **Bloque:** D

## Por qué esta fase
Lighthouse no evalúa la organización de los componentes: son las secciones "árbol de carpetas" y "gestión del estado" del README la que sirve de informe de estructuración (Cr2.3). Una entrega incompleta pierde puntos fáciles.

## Lo esperado (sección 9 del PDF)
- Código lanzable con `npm install && npm run dev`, **sin `node_modules`**
- `rapports/`: Lighthouse (Accesibilidad) o WAVE para **cada una** de las 3 vistas + un Lighthouse general (Performance, Accesibilidad, Buenas prácticas) del tablero
- README: framework y por qué; comandos de lanzamiento (API + front); arborescence comentada; gestión del estado (dónde vive qué y por qué); 2 capturas responsive; "mejoras posibles" (3 puntos mínimo: lo que la herramienta detectó + lo que corregirías); lo que falta; repositorios de clase consultados
- Archivo: `Partiel1_NomPrenom.zip` con `src/`, `package.json`, configs, README, `rapports/`

## 📖 Documentación oficial
- Lighthouse: https://developer.chrome.com/docs/lighthouse/overview
- WAVE: https://wave.webaim.org/

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | Exporta los informes Lighthouse/WAVE de las 3 vistas + el general en `rapports/` (raíz, no en `src/`). | 🎯 |
| M2 | Completa el README siguiendo la lista de arriba. | 🎯 |
| M3 | Crea el ZIP sin `node_modules` (con Git, que ya ignora `node_modules`: `git archive --format=zip -o Partiel1_NomPrenom.zip HEAD`; para dejar fuera `ruta/`, `sujet/` y `practica/`, añádelos a un `.gitattributes` con `export-ignore`. Doc: https://git-scm.com/docs/git-archive). Descomprímelo en otra carpeta y verifica que arranca con `npm install && npm run dev`. | 🎯 |
| M4 | Pasa la checklist de la sección 13 del PDF punto por punto. | 🎯 |

## Criterios de dominio
- [ ] La checklist del PDF está completa
- [ ] El ZIP descomprimido arranca
