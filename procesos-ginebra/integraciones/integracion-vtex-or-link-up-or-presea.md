# 🧩 Integración Vtex | Link Up | Presea

## Descripción

A continuación se detalla la integración de la plataforma de Vtex de Ginebra con su ERP, Presea.

### Flujo de la integración

<figure><img src="../../.gitbook/assets/image (127).png" alt=""><figcaption></figcaption></figure>

1. **Consulta de Stock y Precios en Presea**

Para realizar esta integración Link Up se comunica mediante API con Presea para tomar&#x20;

* **Stock:**&#x20;
  * Link Up consulta el stock a actualizar mediante API a Presea, sobre el depósito principal 10 (ID:1\_1), empresa 10.
  * Link Up guard localmente el stock que informa Presea cada vez.
  * Link Up implementa una metodología comparativa > Comparar el stock que informa actualmente con el que informó por última vez.
  * Los SKU que Presea no informó es porque ya no tienen stock, por lo tanto Link Up al no recibirlos supone que están en cero e informa eso a Vtex.
  * Si aparece un nuevo SKU se crea e informa normalmente a Vtex
  * Horarios de actualización de stock: 08:45hs, 09:45hs, 10:45hs, 11:45hs, 12:45hs, 13:45hs, 14:45hs, 15:45hs, 16:45hs, 17:45hs, 18:45hs
  * [Documentación](https://docs.google.com/document/d/1ezUd58BvNjXOQKB4yuMyVWtv7LMv6ozH/edit?usp=drive_link\&ouid=106072476272942631424\&rtpof=true\&sd=true) Presea
* **Precios:**
  * Link Up mediante API consulta Precios a actualizar en Presea hacia VTEX.
  * Horarios de actualización: 08:15hs, 11:15hs (añadido principios de mayo 2025), 13:15hs, 15:15hs, 17:15hs, 18:15hs, 19:15hs, 23:15hs
  * [ Documentación](https://docs.google.com/document/d/1ezUd58BvNjXOQKB4yuMyVWtv7LMv6ozH/edit?usp=drive_link\&ouid=106072476272942631424\&rtpof=true\&sd=true)

2. **Actualización de Stock y Precios en Vtex**

Link Up con la información recibida impacta los cambios de precios y stock vía API en Vtex.

3. &#x20;**Buscar Órdenes en Vtex**

Link-Up es el responsable de buscar las nuevas órdenes que generan en VTEX para que luego sean normalizadas para su futuro procesamiento al ser informadas al ERP (Presea). Esta integración está realizada por API, haciendo llamadas a las APIs de Vtex.

* Vtex manda la notificación de la orden (ID solamente).
* Link Up busca la orden por API a Vtex con ese ID.
* Se guarda y se informa por API a Presea.

4. **Informar Ventas a Presea**

Link-Up luego de tener procesada una venta en VTEX, crea un archivo con todas las ventas que debe informar.

* Horarios de actualización:
  * Cada una hora -> 01:30hs, 02:30hs, 03:30hs, 04:30hs, 05:30hs, 06:30hs, 07:30hs, 08:30hs, 09:30hs, 10:30hs, 11:30hs, 12:30hs, 13:30hs, 14:30hs, 15:30hs, 16:30hs, 17:30hs, 18:30hs, 19:30hs, 20:30hs, 21:30hs, 22:30hs, 23:30hs, 00:30hs (repite el ciclo)
* Dentro de este paso se deben tener en cuenta los siguientes:
  * Generación de recibo de cobranzas →[ Documentación](https://docs.google.com/document/d/1X3GCC115nCBzAc3mILsH3lsru4pSB2zx/edit?usp=drive_link\&ouid=109764871580391982102\&rtpof=true\&sd=true)
  * Dar de alta cliente + dar de alta la nota de venta - Se unifican →[ Documentación](https://docs.google.com/document/d/1AMnBE2Ei7EOkkGiZnHQm3C4D9L7G3aqG/edit?usp=drive_link\&ouid=109764871580391982102\&rtpof=true\&sd=true)

5. **Cambios de estado pedidos en Presea**

Link Up consulta a Presea el estado de facturación de los pedidos:

* Si la respuesta informa que el estado del pedido es FACTURADO se procede a informar a Vtex el cambio de estado del pedido correspondiente.
* Si la respuesta es un código de error o el estado de la facturación es PENDIENTE no se realiza ninguna acción y en la próxima ejecución del método se repetirá el proceso, esto hasta que cambie de estado del pedido y corresponda impactarlo en Vtex
* Horarios de actualización:
  * Cada una hora entre las 08:00 hs y 00:00 hs -> 08:00hs, 09:00hs, 10:00hs, 11:00hs, 12:00hs, 13:00hs, 14:00hs, 15:00hs, 16:00hs, 17:00hs, 18:00hs, 19:00hs, 20:00hs, 21:00hs, 22:00hs, 23:00hs, 00:00hs (repite el ciclo)
* [Documentación](https://docs.google.com/document/d/1cg_b3q9IRtitHNlO_5m9AZIJv5Ab5lPP/edit?usp=drive_link\&ouid=109764871580391982102\&rtpof=true\&sd=true)

6. **Cambio de estado de la orden en Vtex**

Con esta información Link Up vía API genera el cambio de estado de cada orden a “Facturado”, y se adjunta el nº de factura recibido por Presea.<br>

7. **Cancelación reservas:** (fuera de Presea, lo hace solo Link Up)

Cancelación de reservas de pedidos que no han registrado pagos en determinado periodo de tiempo (24hs)

Mediante un cron, se dispara la ejecución del proceso que consta de los siguientes pasos:

* Consultar los pedidos que no presenten pagos en las últimas 24hs en Vtex
* Se itera el listado de pedidos y por cada una de ellos se realiza la cancelación de stock reservado.
* Horario de ejecución: 07:50hs
* [API vtex](https://developers.vtex.com/docs/api-reference/logistics-api#post-/api/logistics/pvt/inventory/reservations/-reservationId-/cancel) para ejecutarlo

### Información útil:

* Horarios donde se ejecutan los métodos →[ Link](https://docs.google.com/spreadsheets/d/1ehV-yjakeHMYtvuqp-ltXoIjKzIIbykf/edit?gid=888340102#gid=888340102)
* [Documentación Infra](https://drive.google.com/file/d/1MFZx9RxhW8tGB7vcq4fVviFyNhuUP8Ch/view)
* Webservice de prueba > URL[ https://ginebra.neuralsoft.com:4430/WSGinebraPrueba/Service.svc/run/?key=ljm159](https://ginebra.neuralsoft.com:4430/WSGinebraPrueba/Service.svc/run/?key=ljm159)

### Extracción de parámetros encriptados para enviar mails "limpios" a Presea

Ginebra tiene configurado los pedidos con **tipo de máscara de conversación > Simple** en Vtex

Sin embargo los mails igual viajan con una parte enmascarada, ejemplo: [vvargas@randstad.com.ar-250402745336b.ct.vtex.com.br](mailto:vvargas@randstad.com.ar-250402745336b.ct.vtex.com.br)

Es por eso que desde Link Up se armó un desarrollo para eliminar los parámetros que no corresponden al mail real del cliente y así disponibilizar este dato limpio al ERP.

De esta manera Presea puede enviar sin problemas la factura generada al mail recibido dentro del detalle del pedido
