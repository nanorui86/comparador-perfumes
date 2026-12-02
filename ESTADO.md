# Estado del proyecto

Última actualización: 02/12/2026. Este archivo es la fuente de verdad para retomar el trabajo:
las conversaciones no lo son.

## Dónde está cada cosa

- `Code.gs`: backend en Apps Script (scrapers, revisión diaria, mail, planilla).
- `Index.html`: la pantalla.
- `README.md`: cómo funciona cada pieza y por qué.
- Los datos viven en una planilla de Google (pestañas `Favoritos`, `Seguimiento`, `Historial`,
  `Historial mensual`); el código se pega a mano en el proyecto de Apps Script y hay que crear una
  **versión nueva** de la implementación para que se vea.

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

## Búsquedas guardadas sin revisar (diagnóstico del 2/12/2026, sin arreglar)

Llegó un mail de la revisión: "Se acabó el tiempo y 5 búsquedas guardadas quedaron sin revisar".
Confirma que la revisión y el mail funcionan. La causa, leída en el código (falta confirmar con
las duraciones en **Ejecuciones** y la cantidad total de búsquedas guardadas):

- Siguiendo y Vigilancia comparten la misma corrida: Siguiendo va primero y puede usar casi todo
  el tiempo; a Vigilancia le queda lo que sobre hasta los 320 s.
- `revisarFavoritos_` recorre siempre en el mismo orden: si no alcanza, quedan afuera siempre las
  mismas, así que "se vuelve a intentar mañana" no garantiza que se revisen.
- El tope se mira antes de empezar cada búsqueda: una que arranca cerca de los 320 s puede pasar
  los 6 minutos y cortar la corrida antes del mail.

Propuesto, esperando decisión: disparador propio para Vigilancia a otra hora; empezar por las que
hace más que no se revisan; poner "Comparador de perfumes" en el asunto del mail.

## Pendiente

1. **West Import (decidido el 30/10/2026: se deja como está y se rechequea pasado el Cyber
   Monday).** Sus descuentos (Cyber Monday desde el 2/11/2026, efectivo y transferencia, listas
   mayoristas) no están en ningún dato de la página. También se probó el carrito de prueba de
   Shopify (`/cart/add.js` + `/cart.js`): devuelve el precio de lista sin descuento, así que
   tampoco sirve para averiguarlo. Hoy se muestra su precio de lista. Si hay que reflejarlo, se
   carga a mano con `descuentoTransferencia` en `SITES` una vez confirmado el porcentaje real
   (se confirma mirando el pago en la web, no en el código).
2. ~~Desplegar~~ y ~~`probarMail()`~~: hechos el 30/10/2026 (el mail de prueba llegó).
3. **Lunes 2/11/2026:** mirar en **Ejecuciones** si `revisarFavoritosYAlertar` corrió el fin de
   semana y a las 9 de ese día; si no hay ninguna corrida, ejecutar `activarRevisionDiaria()` una
   vez y revisar **Activadores**. Ese mismo día arranca el Cyber Monday: aprovechar para mirar el
   descuento real de West Import en su pago (ver punto 1).
4. Después de desplegar, los productos de Idalium ya seguidos pueden mostrar una "baja" de golpe:
   es la corrección del precio, no una baja real.
5. Rincón Perfumado (WooCommerce) era la próxima candidata a compra directa al carrito.

## Trampas conocidas

- `Code.gs` está en LF e `Index.html` en CRLF: al editar con scripts, respetarlo.
- `google.script.run` no puede devolver `Date`: las fechas viajan como texto ISO.
- Este repo es público: no escribir direcciones de mail ni nombres de personas.
