# Fase 06 — Estado global: usuario actual, Context, selector

**Duración estimada:** 4 h · **Bloque:** B · **Carpeta:** `src/context/`

## Por qué esta fase
Cr2.3 penaliza el **prop drilling en 4 niveles** y los **datos duplicados**. El usuario actual y sus acciones los usan el header, el tablero, los retos y los badges: viven en un Context. Es la fase que resuelve tu bloqueo principal (dónde vive el estado).

## Conceptos (checklist)
- [ ] Repaso: `useState`, estado elevado al padre común, callback hacia arriba (`onChange={setUserId}`)
- [ ] Prop drilling: qué es y cuándo se vuelve un problema
- [ ] `createContext`, `<Provider value>`, `useContext`, hook propio `useUser()`
- [ ] Qué va en el contexto: `userId`, `setUserId`, datos cargados, `actions` (copia local), `loading`, `error`, funciones `validateChallenge` / `retryChallenge`
- [ ] Qué **no** va: score, racha, impacto… (se calculan con `utils/`)
- [ ] Select controlado: `value` + `onChange`; `Number(e.target.value)` (los ids son números, el select devuelve strings)
- [ ] Datos estáticos (catálogo de retos, badges, objetivos): cargarlos una sola vez

## Teoría clave (Claude: ≤5 líneas)
- Props = el padre pasa el dato a su hijo directo. Context = el dato está "en el aire" para todos los descendientes del Provider. Usar Context cuando muchos componentes lejanos necesitan el mismo dato.
- Conexión: el README (fase 14) debe justificar esta elección ("gestión del estado: dónde vive qué y por qué").

## 📖 Documentación oficial
- Compartir estado: https://react.dev/learn/sharing-state-between-components
- Context: https://react.dev/learn/passing-data-deeply-with-context
- Escalar con reducer + context: https://react.dev/learn/scaling-up-with-reducer-and-context ⭐
- Select: https://react.dev/reference/react-dom/components/select

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | KR3 en la carpeta de katas: select + estado elevado en `App`, sin Context. Dibuja el flujo de props en ASCII. | 🔁 KR3 |
| M2 | Imagina el mismo flujo con 4 niveles (App → Layout → Header → SelectUser) y explica el problema. | |
| M3 | `UserContext` + `UserProvider` + `useUser()`. El Provider hace el `useEffect` de carga con `loadUserData(userId)`. | 🎯 🔁 KR5 |
| M4 | `SelectUser` en el header: lee y escribe con `useUser()`. `label` asociado. | 🎯 |
| M5 | Tablero provisional: saludo con `{firstName}` + `computeScore` sobre las `actions` del contexto. Cambia Léa ↔ Karim: 0 ↔ 115. | 🎯 |
| M6 | Escribe 5 líneas para el README: qué hay en el contexto, por qué, y qué se calcula en lugar de guardarse. | 🎯 entregable |

## Errores típicos
- Usar una variable antes de su `useState` → `Cannot access 'x' before initialization`
- `find(u => u.id === selectedId)` con número contra string → `undefined`
- Guardar el score en un `useState` además de las acciones → datos duplicados

## Criterios de dominio
- [ ] KR3 < 10 min y KR5 < 12 min
- [ ] Explica en 3 frases por qué Context y no props aquí
