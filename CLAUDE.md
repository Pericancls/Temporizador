# CLAUDE.md — Temporizador de David

Lee esto al iniciar cada sesión. El detalle completo (historia, módulos, datos, errores pasados) está en `handoff.md` y el mapa del código en `README.md`.

## Quién y para qué
David (dueño de PICUM, carpintería; estudiante de maestría en ITESO) usa esta app para planear su día, cronometrar actividades por bloques y medir en qué se le va el tiempo.

**Objetivos (la regla para todo):**
1. Aprovechar el día: **Eficiencia** (min reales 5:00–23:00 / 1080) y **Efectividad** (terminadas / planeadas, `dst`).
2. Probar técnicas con método científico: una a la vez, 2 semanas, contra la línea base (27 nov – 10 dic 2026, `BASE` en `js/metricas.js`; no meter técnicas nuevas en ese periodo).
3. Constancia: bajar la variación diaria, no solo subir el promedio.
4. Micro-hábitos sí/no: planear mañana, ejercicio, dormir ≤ 11:15 pm.
5. **Simplificar**: que la app no sea fuente de distracción.

## Cómo trabajar con David
- Español mexicano informal. Respuestas **cortas**, legibles en iPhone. Prefiere gráficas, odia el texto.
- Pide un cambio → se hace, se prueba, se publica y se le da el link `https://pericancls.github.io/Temporizador/?v=NNN`. No pedir permiso para cosas claras; preguntar solo si es ambiguo.
- **Antes de mandarle el link, verificar** que `origin/main` tenga el `APP_VER` nuevo y que el cambio realmente se vea.
- Cambios chicos: prueba rápida. Funciones nuevas: prueba completa con Playwright y captura.
- Cambia de idea rápido: hacer lo último que pidió.
- Corregirlo y sugerir mejoras si algo choca con sus objetivos (sobre todo el 5). No darle la razón en todo.
- **No borrar funciones ni datos sin confirmarlo con él.**
- "Derecha/izquierda" en sus capturas = la pantalla que él ve.

## Publicar (siempre así)
1. Subir versión en `index.html`: `APP_VER=NNN`, todos los `?v=NNN` y la etiqueta `>vNNN<`.
2. Probar con Playwright (plantilla en `handoff.md`); `pageerror` debe quedar vacío.
3. `head -1 index.html` debe ser `<!DOCTYPE html>`.
4. Commit `vNNN: descripción corta`, `git pull --rebase`, push a `main` (GitHub Pages publica solo).
5. Verificar: `git show origin/main:index.html | grep -o "APP_VER=[0-9]*"`.

## No repetir
- Nunca editar HTML/JS con `sed` (rompió la v99). Usar Edit o Python con `assert old in s`.
- No reescribir `innerHTML` de elementos clicables cada segundo (se pierden clics); actualizar `textContent`.
- `toast(msg, btn, fn)`: `fn` es un **string** para `onclick`, no una función.
- Revisar que una clase CSS nueva no exista ya en `css/app.css` (el orden de reglas importa).
- No agregar tiempo automático (se quitó `AUTO_EXTRA`).
- Clave nueva sincronizada: agregarla en `store()` de `core.js`, en `sync.js` (`pushSync`, `applyRemote`, `onLogin` en sus dos `ref.set`) y en la exportación de `registro.js`.

## Estado
- Versión publicada: v148 (4 dic 2026). Mantener esta línea al día.
- v148: en iPhone/iPad, "Agregar al Calendario" abre directo la tarjeta del Calendario (data URL `text/calendar`) en vez de crear archivo/compartir.
- Pendiente después del 10 dic: fijar objetivo con la línea base, Cp/Cpk, prueba t por técnica, regresión con CSV.
