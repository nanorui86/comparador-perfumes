# Estado del proyecto

Última actualización: 02/12/2026. Este archivo es la fuente de verdad para retomar el trabajo:
las conversaciones no lo son.

## Dónde está cada cosa

- `Code.gs`: backend en Apps Script (scrapers, revisión diaria, mail, planilla).
- `Index.html`: la pantalla.
- `README.md`: cómo funciona cada pieza y por qué.
- Se publica con `clasp`. El usuario también edita en el editor web: antes de subir, bajar el
  proyecto a otra carpeta y comparar. En vivo el backend se llama `Código.js` y todo está en LF.
- Los datos viven en una planilla de Google (pestañas `Favoritos`, `Seguimiento`, `Historial`,
  `Historial mensual`).

## Qué se hizo (octubre 2026)

- **Siguiendo agrupado por marca** en secciones plegables; las fichas se mueven arrastrándolas
  (dentro de una marca o hacia otra). La marca sale de lo puesto a mano, de la que publica la
  tienda (Pedix) o del nombre.
- **Revisión diaria más robusta:** empieza por la prioridad alta, reparte el tiempo (Apps Script
  corta a los 6 minutos) y relee la planilla justo antes de escribir.
- **Mail:** los avisos se anotan como enviados solo después de que el mail salió. Antes se
  anotaban durante la revisión y un envío caído los perdía para siempre. Detalle en el README.
- **Descuentos corregidos:** Pedix usa `priceDiscount` como precio de venta (`price` es el
  tachado); Empretienda aporta el precio con transferencia; se muestra el precio de lista tachado.

## Decisiones tomadas (no volver a discutirlas)

- Sin flechas ▲▼ para ordenar: se arrastra con el mouse. No hay arrastre táctil a propósito.
- El aviso de stock es de un solo uso y se decide por el estado de hoy, no por el cambio.
- "No se sabe" nunca borra un "sin stock" ni dispara un aviso.
- Los avisos se confirman después de mandar el mail, nunca antes.
- La columna `Orden` de `Seguimiento` guarda el orden de arrastre.

## Búsquedas guardadas sin revisar (2/12/2026, mejorado, tiempo todavía justo)

Llegó un mail de la revisión: "Se acabó el tiempo y 5 búsquedas guardadas quedaron sin revisar".
Confirma que la revisión y el mail funcionan. La causa, leída en el código (falta confirmar con
las duraciones en **Ejecuciones** y la cantidad total de búsquedas guardadas):

- Siguiendo y Vigilancia comparten la misma corrida: Siguiendo va primero y puede usar casi todo
  el tiempo; a Vigilancia le queda lo que sobre hasta los 320 s.
- `revisarFavoritos_` recorre siempre en el mismo orden: si no alcanza, quedan afuera siempre las
  mismas, así que "se vuelve a intentar mañana" no garantiza que se revisen.
- El tope se mira antes de empezar cada búsqueda: una que arranca cerca de los 320 s puede pasar
  los 6 minutos y cortar la corrida antes del mail.

Datos del usuario (2/12/2026): 6 búsquedas en Vigilancia y 17 productos en Siguiendo; primera
vez que llega el aviso. En Ejecuciones, las últimas corridas (casi a las 10): 133 s y 334 s. La de
334 s está en el límite. Falta confirmar que las dos sean de `revisarFavoritosYAlertar` (dos en la
misma mañana indicaría un disparador duplicado).

**Hecho y publicado el 2/12/2026 con clasp (versión 68):** Vigilancia empieza por la búsqueda que
hace más que no se revisa (columna `Última revisión` de `Favoritos`) y el asunto del mail dice
"Comparador de perfumes".

**West Import ahora se llama Paris Perfumeria** (cambio hecho por el usuario en el editor, versión
67, que no estaba en el repo). El cambio de nombre había dejado sin revisar los productos guardados
como "West Import" y sin botones de compra; arreglado en la 68 (`antes` en `SITES`, `esParis` en
`Index.html`).

**Horario propio para Vigilancia, publicado el 2/12/2026 (versión 69):** Siguiendo cerca de las 9
(`revisarFavoritosYAlertar`) y Vigilancia cerca de las 11 (`revisarVigilanciaYAlertar`), cada una
con su mail. En Ejecuciones había dos corridas de la función vieja la misma mañana (133 s y 334 s):
indica un disparador duplicado.

**Activado el 2/12/2026:** el usuario ejecutó `activarRevisionDiaria` y confirmó que quedaron los
dos activadores. Si vuelve el aviso de "quedaron sin revisar", mirar las duraciones en Ejecuciones.

## Pendiente

1. **West Import:** se muestra su precio de lista. El 2/12/2026 el usuario pidió no ocuparse más;
   no volver a preguntar (si algún día hay un porcentaje fijo: `descuentoTransferencia` en `SITES`).
2. ~~Desplegar~~ y ~~`probarMail()`~~: hechos el 30/10/2026 (el mail de prueba llegó).
3. ~~Confirmar que el disparador diario corre~~: confirmado por el mail recibido el 2/12/2026.
4. Después de desplegar, los productos de Idalium ya seguidos pueden mostrar una "baja" de golpe:
   es la corrección del precio, no una baja real.
5. Rincón Perfumado (WooCommerce) era la próxima candidata a compra directa al carrito.

## Trampas conocidas

- `Code.gs` está en LF e `Index.html` en CRLF: al editar con scripts, respetarlo.
- `google.script.run` no puede devolver `Date`: las fechas viajan como texto ISO.
- Este repo es público: no escribir direcciones de mail ni nombres de personas.
