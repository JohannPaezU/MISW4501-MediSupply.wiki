# Escenarios de Calidad (Latencia)

<table border="1" cellspacing="0" cellpadding="5" width="100%">
  <tr>
    <td colspan="2" width="50%">
        <b>ID:</b>
        <a href="https://proyecto-final-grupo-009.atlassian.net/browse/SCRUM-42?atlOrigin=eyJpIjoiOWM5MTdkM2U5YjQwNDg4MThjNWExMzkzNWMzMzAyMTgiLCJwIjoiaiJ9">EC001</a>
    </td>
    <td width="25%"><b>Latencia</b></td>
    <td width="25%"><b>Versión</b> 1.0</td>
  </tr>
  <tr>
    <th width="25%">Fuente</th>
    <th width="25%">Estímulo</th>
    <th width="25%">Artefacto</th>
    <th width="25%">Ambiente</th>
  </tr>
  <tr>
    <td width="25%">Usuario comercial</td>
    <td width="25%">Consulta el inventario en tiempo real desde la aplicación móvil</td>
    <td width="25%">Sistema (módulo de inventario)</td>
    <td width="25%">En operación normal<br><strong>(100 usuarios concurrentes)</strong></td>
  </tr>
  <tr>
    <th colspan="2" width="50%">Respuesta</th>
    <th colspan="2" width="50%">Medida de la Respuesta</th>
  </tr>
  <tr>
    <td colspan="2" width="50%">El sistema devuelve la disponibilidad de productos y calcula la fecha estimada de entrega</td>
    <td colspan="2" width="50%">En 2 segundos o menos <strong>(≤ 2 segundos)</strong></td>
  </tr>
</table>

<br>
<br>

<table border="1" cellspacing="0" cellpadding="5" width="100%">
  <tr>
    <td colspan="2" width="50%">
        <b>ID:</b>
        <a href="https://proyecto-final-grupo-009.atlassian.net/browse/SCRUM-43?atlOrigin=eyJpIjoiYTc4NWNmOGM5OTdhNDNlZmExZDkxMDA5YzIwYTJmNzUiLCJwIjoiaiJ9">EC002</a>
    </td>
    <td width="25%"><b>Latencia</b></td>
    <td width="25%"><b>Versión</b> 1.0</td>
  </tr>
  <tr>
    <th width="25%">Fuente</th>
    <th width="25%">Estímulo</th>
    <th width="25%">Artefacto</th>
    <th width="25%">Ambiente</th>
  </tr>
  <tr>
    <td width="25%">Cliente institucional</td>
    <td width="25%">Consulta el estado de un pedido desde la aplicación</td>
    <td width="25%">Sistema (módulo de seguimiento de pedidos)</td>
    <td width="25%">En operación normal<br><strong>(1000 usuarios concurrentes)</strong></td>
  </tr>
  <tr>
    <th colspan="2" width="50%">Respuesta</th>
    <th colspan="2" width="50%">Medida de la Respuesta</th>
  </tr>
  <tr>
    <td colspan="2" width="50%">El sistema muestra el estado del pedido (recibido, en preparación, en tránsito, entregado o devuelto) con la información actualizada</td>
    <td colspan="2" width="50%">En 1 segundo o menos <strong>(≤ 1 segundos)</strong></td>
  </tr>
</table>
