# Fase 11 — Estados de la interfaz: carga, error, vacío, lleno

**Duración estimada:** 2 h · **Bloque:** C

## Por qué esta fase
El examen exige 4 estados y prohíbe la pantalla en blanco. Además, el tono de Ecoda es "100 % ánimo, 0 % culpa".

## Lo que ve el usuario
- **Carga**: indicador anunciado (`aria-busy="true"` o texto de carga)
- **Error**: mensaje claro ("no se pudieron cargar tus datos, verifica que la API esté lanzada"; el PDF da el texto exacto)
- **Vacío (Léa)**: mensajes de ánimo (tipo "tu primer reto te espera") en lugar de listas vacías
- **Lleno (Karim)**: los datos reales

## Conceptos (checklist)
- [ ] `loading` y `error` del contexto
- [ ] Orden de los `if`: carga → error → vacío → datos
- [ ] `role="status"` / `role="alert"`
- [ ] Vocabulario: nunca "fallado" ni "fracasado" (en el PDF: "raté", "échoué")

## 📖 Documentación oficial
- Renderizado condicional: https://react.dev/learn/conditional-rendering
- aria-busy: https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Attributes/aria-busy
- role status: https://developer.mozilla.org/es/docs/Web/Accessibility/ARIA/Roles/status_role

## Misiones

| # | Misión | Marca |
|---|---|---|
| M1 | Carga y error en las 3 vistas. Apaga la API: mensaje claro, sin pantalla blanca. | 🎯 |
| M2 | Estados vacíos de Léa: feed, badges, racha 0, score 0, con textos de ánimo. | 🎯 |
| M3 | Revisa todos los textos: ninguno culpabilizador. | 🎯 |

## Criterios de dominio
- [ ] Los 4 estados verificados en las 3 vistas
