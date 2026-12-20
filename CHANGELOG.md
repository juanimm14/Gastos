# Changelog — Mis Gastos (PWA)

## v1 — 2026-08-06
Primera conversión a PWA instalable, sobre la base del `index (15).html` original.

- Agregado `manifest.json` (íconos, `display: standalone`, color de marca).
- Agregado `sw.js` (cache del shell, network-first, deja pasar Firebase/Firestore sin interceptar).
- Meta tags PWA en `index.html` (theme-color, apple-mobile-web-app-*, viewport-fit=cover).
- Inputs móviles a 16px (evita zoom automático al enfocar en iOS/Android).
- Botones de ícono con tap target mínimo de 34px.
- `padding` con `env(safe-area-inset-*)` en body y toast.
- Eliminado el comentario de instrucciones de setup de Firebase (quedaba público en el repo).
- Verificado en producción: manifest, sw registration y íconos responden 200 en `juanimm14.github.io/Gastos/`.

Snapshot completo de esta versión en `versions/v1/`.

## v2 — 2026-08-06
Mejoras visuales: consistencia entre plataformas y alineación de datos.

- Reemplazados todos los emojis de íconos (✏️ 🗑 💰 📋 🔒 🔓) por SVG inline propios — antes se veían distinto en cada SO (Windows/Android/iOS render diferente los emoji de color).
- Badges "Pagado/Pendiente" ahora usan un check/x en SVG en vez de los caracteres ✓/✗.
- Arreglado el alineado de columnas: los montos no quedaban en una columna prolija porque cada fila calculaba su propio ancho de columna ("auto") de forma independiente. Ahora las columnas monto/estado/acciones tienen ancho fijo.
- Arreglado que las filas de tarjetas (sin badge de estado) y las de "Cobrado" (con una columna extra vacía) tenían distinta cantidad de columnas que las filas normales, lo que corría todo el contenido. Ahora todas las filas usan siempre las mismas 4 columnas.
- Limpiado el texto de los toasts ("Guardado", "Monto manual guardado") sin símbolos sueltos.
- Verificado: sintaxis del script validada con `node --check`.

Snapshot completo de esta versión en `versions/v2/`.

## v3 — 2026-08-06
Fix de un bug de overflow reportado (algunos botones de eliminar se salían de la tarjeta) + mejoras de visibilidad.

- **Bug fix**: la columna de nombre usaba `1fr` puro, que en CSS Grid no se achica por debajo del contenido — con nombres largos empujaba el resto de la fila (botón eliminar incluido) fuera de la tarjeta. Cambiado a `minmax(0,1fr)` para que el nombre ahora se ajuste (haga wrap) en vez de desbordar.
- El botón de editar (lápiz) no tenía fondo y era casi invisible al lado del de eliminar (que sí tiene chip rosado). Ahora los botones de ícono `btn-ghost` tienen un fondo gris suave, igual de visibles que el de eliminar.
- Números grandes del resumen final (`rf-val`) ahora usan la tipografía serif de marca (`DM Serif Display`) en vez de la sans en negrita — más identidad visual.

Snapshot completo de esta versión en `versions/v3/`.

## v4 — 2026-08-06
Indicador de versión + Dashboard separado.

- Agregado un badge chiquito abajo a la izquierda (`v4`) para confirmar de un vistazo qué versión está viendo el navegador — útil porque el service worker cachea contenido.
- Nueva pestaña **Dashboard**, separada de la carga de gastos: selector "Gastos / Dashboard" en la tira del mes.
  - **Gastos**: solo secciones, extras y cobrado — la pantalla de carga quedó más liviana.
  - **Dashboard**: resumen final + los 3 gráficos (por sección, cobrado vs gastos, pagado vs pendiente), con título grande en serif.
- La vista elegida se guarda en `localStorage` y se mantiene al cambiar de mes.

Snapshot completo de esta versión en `versions/v4/`.

## v5 — 2026-08-06
Investigación de un corte horizontal reportado por captura de pantalla.

- El screenshot mostrado era de la **v3 en producción** (sin badge ni Dashboard todavía — esos son de v4, aún no subida).
- Probé reproducir el corte inyectando el HTML/CSS real de la app en la página en vivo a 700px, 960px y 1265px de ancho, con datos representativos (montos grandes, badges, etc.) — no logré reproducir overflow en ningún caso; la hipótesis más probable es un glitch transitorio del reflow al cargar las tipografías.
- Agregado `overflow-x: hidden` + `max-width: 100%` en `html, body` como red de seguridad: nada en el diseño necesita scroll horizontal de página completa (la barra de resumen ya tiene su propio scroll interno), así que esto elimina la categoría de bug sin costo visual, se haya encontrado la causa exacta o no.

Snapshot completo de esta versión en `versions/v5/`.

## v6 — 2026-08-06
El badge de versión estaba escondido (esquina inferior izquierda, letra chica, semi-transparente) — pasó desapercibido.

- Movido el badge de versión al lado del título "Mis Gastos" en el header, como una píldora azul bien visible (`v6`), en vez de una marca de agua tenue en una esquina.

Snapshot completo de esta versión en `versions/v6/`.

## v7 — 2026-08-06
Bug real confirmado con captura del celular (APK) y de la web: el botón de eliminar se salía de la tarjeta.

- **Causa**: la columna de acciones (editar+eliminar) quedó fijada en 66px (desktop) / 60px (mobile) en el fix de v3, pero los dos botones con su padding necesitan ~68-70px — no entraban, y al no poder achicarse (los botones tienen `min-width`), se salían de la columna y de la tarjeta. Pasaba en escritorio y en mobile, por eso se veía tanto en la web como en la APK.
- **Fix**: columna de acciones ampliada a 86px (desktop) / 84px (mobile).
- Verificado con medición real (no estimada) inyectando el HTML/CSS actualizado en la página en vivo: 0px de desborde en 1280px y en 375px (ancho de celular típico).

Snapshot completo de esta versión en `versions/v7/`.

## v8 — 2026-10-05
Rediseño completo de la interfaz siguiendo el mockup (app móvil con barra inferior). **Los datos de Firestore no cambian**: lo que ya cargaste se ve igual.

- Nueva navegación inferior: **Inicio · Gastos · (+) · Ingresos · Más**.
- **Inicio**: resumen del mes (Gastos, Ingresos, Diferencia, Pendiente), dona de gastos por categoría y barra Pagado vs Pendiente.
- **Gastos**: lista de categorías con ícono, barra de progreso y "N pagados · M pendientes"; buscador en vivo, filtros (Todas/Pagadas/Pendientes) y hoja de filtros con categoría y orden.
- **Detalle de categoría**: encabezado de color, Pagado/Pendiente, filas con estado tocable, cuotas, menú ⋮ (editar / marcar / eliminar).
- **Agregar / editar gasto** en hoja inferior, con selector de categoría en grilla y alta de categoría nueva (color + ícono).
- **Ingresos**: cobrado + ingresos extra, con conceptos expandibles.
- Selector de mes (calendario), menú Más (filtros, nueva categoría, copiar mes, cerrar sesión) y versión visible en el encabezado.
- Se mantiene: monto automático de Débito desde cada tarjeta (con modo manual), cuotas con fecha de fin, conceptos con varios cobros en "Extras".
- Se elimina de raíz el bug de botones que se salían de la tarjeta (filas con flex en vez de grilla de ancho fijo). Verificado sin desborde hasta 340px.
- "Copiar mes anterior" ahora también reinicia el pago y avanza cuotas dentro de los conceptos de "Extras".
- Pruebas automáticas (56 verificaciones) de totales, alta/edición/baja, filtros, ingresos y copia de mes.
- No incluido por no existir en tus datos: fecha y repetición del gasto (pantalla 8 del mockup).

Snapshot completo en `versions/v8/`.

## v9 — 2026-10-05
Primera APK de Mis Gastos (Capacitor, `C:\Users\juani\Desktop\Gastos-App`, appId `com.juanimm.gastos`).

- Dentro de la app: botón **atrás** de Android (cierra hoja → vuelve del detalle → vuelve a Inicio → sale) y color de los íconos de la barra de estado según la pantalla.
- Ingreso con Google dentro de la APK: muestra un aviso claro (no funciona en el WebView); usar email y contraseña.
- Ícono de la app (el `$` azul) y nombre "Mis Gastos".
- APK: `Gastos-App\Gastos-v9-debug.apk`.

Snapshot completo en `versions/v9/`.

## v10 — 2026-10-23
Fix: "Copiar mes anterior" mostraba "Error al copiar" y no copiaba nada.

- **Causa**: al avanzar las cuotas, los cobros que no tenían el campo `cuotas` (conceptos de "Extras" viejos, gastos cargados sin cuotas) quedaban con `cuotas: undefined`, y Firestore rechaza valores `undefined`; el guardado fallaba y se cancelaba toda la copia.
- Los cobros sin cuotas ahora se copian tal cual; con cuotas avanzan un mes y los terminados se descartan.
- Todo guardado pasa por una limpieza de campos `undefined`, para que no vuelva a pasar por otra vía.
- Si algo falla al copiar, el aviso ahora indica el motivo real.
- Reproducido y verificado con un simulador que rechaza `undefined` igual que Firestore.

Snapshot completo en `versions/v10/`.

## v11 — 2026-10-23
Opción para elegir qué gastos se repiten al "Copiar mes anterior".

- Nuevo interruptor **"Se repite el mes siguiente"** al agregar y al editar un gasto o un concepto de Extras. También en el menú ⋮ ("No repetir / Repetir el mes siguiente").
- Por defecto: gastos normales y tarjetas **se repiten**; los conceptos nuevos de **Extras y Variables** (Comida, Nafta…) **no se repiten**.
- Lo ya cargado sin la marca sigue copiándose como antes; se puede cambiar uno por uno.
- Los marcados quedan con la etiqueta **"No se repite"** en la lista.
- "Copiar mes anterior" deja afuera los marcados y avisa cuántos quedaron sin repetir.
- El aviso de la copia ya no se pisa con "Guardado".
- Verificado con pruebas automáticas (16 comprobaciones: qué se copia y qué no, valores por defecto, edición y menú ⋮).

Snapshot completo en `versions/v11/`.

## v12 — 2026-12-20
Los ingresos solo suman cuando están marcados como cobrados.

- Cada ingreso (lista "Cobrado / Ingresos" e "Ingresos extra") tiene estado **Cobrado / Por cobrar**, que se cambia tocando la etiqueta, desde el menú ⋮ o al editar.
- **Ingresos**, **Diferencia / Quedan** y los gráficos usan solo lo cobrado. Lo que está por cobrar no se suma.
- Inicio muestra debajo de Ingresos: "+ $X por cobrar". La pantalla Ingresos muestra Cobrado, Por cobrar y Quedan (cobrado − gastos).
- Al agregar un ingreso, "¿Ya lo cobraste?" arranca **apagado**: no suma hasta que lo marques.
- Ingresos viejos sin marca (cargados antes de esta versión) se consideran cobrados; los ingresos extra que no estaban marcados como cobrados pasan a "por cobrar".
- "Copiar mes anterior": los ingresos copiados vuelven a "por cobrar" con monto en 0.
- Verificado con pruebas automáticas (18 comprobaciones).

Snapshot completo en `versions/v12/`.

## v13 — 2026-12-20
Diseño de escritorio (PC) y accesos más directos a Ingresos.

- **PC (pantallas ≥ 900 px)**: menú lateral fijo con botón **+ Agregar** y accesos a Inicio, Gastos, Ingresos y Más; el contenido usa todo el ancho (tarjetas en columnas); las ventanas de agregar/editar se abren centradas en vez de desde abajo.
- **Inicio**: las tarjetas "Gastos" e "Ingresos" ahora son botones, y arriba a la derecha hay "Gastos ›" e "Ingresos ›".
- En el celular no cambia nada del diseño (barra inferior como antes).
- Capturas del resultado en `versions/v13/capturas/`.

Snapshot completo en `versions/v13/`.
