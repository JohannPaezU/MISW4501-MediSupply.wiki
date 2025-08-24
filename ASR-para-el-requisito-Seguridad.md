# Escenarios de Calidad (Seguridad)

<table border="1" cellspacing="0" cellpadding="5" width="100%">
  <tr>
    <td colspan="2" width="50%">
        <b>ID:</b>
        <a href="https://proyecto-final-grupo-009.atlassian.net/browse/SCRUM-49?atlOrigin=eyJpIjoiMTBkNWVhOGI1Zjc0NGIzY2IzNTg5OWZkMjE1MjQzMDEiLCJwIjoiaiJ9">EC003</a>
    </td>
    <td width="25%"><b>Seguridad</b></td>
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
    <td width="25%">Intenta ingresar al sistema móvil o web para gestionar pedidos</td>
    <td width="25%">Sistema (módulo de autenticación)</td>
    <td width="25%">En desarrollo <strong>(DEV)</strong>, staging <strong>(STG)</strong> y producción <strong>(PROD)</strong></td>
  </tr>
  <tr>
    <th colspan="2" width="50%">Respuesta</th>
    <th colspan="2" width="50%">Medida de la Respuesta</th>
  </tr>
  <tr>
    <td colspan="2" width="50%">Se valida la identidad con credenciales seguras y autenticación multifactor (MFA), garantizando además el cifrado de la sesión y protección de datos</td>
    <td colspan="2" width="50%">El <strong>100%</strong> de los intentos de acceso deben cumplir con MFA y cifrado en tránsito</strong></td>
  </tr>
</table>

<br>
<br>

<table border="1" cellspacing="0" cellpadding="5" width="100%">
  <tr>
    <td colspan="2" width="50%">
        <b>ID:</b>
        <a href="https://proyecto-final-grupo-009.atlassian.net/browse/SCRUM-50?atlOrigin=eyJpIjoiY2QxYTRlYjE3MmQ2NGMwNjgxYzQ3ODk3MWY4YmFlOTMiLCJwIjoiaiJ9">EC004</a>
    </td>
    <td width="25%"><b>Seguridad</b></td>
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
    <td width="25%">Crea un pedido desde la aplicación móvil</td>
    <td width="25%">Sistema (módulo de creación y validación de pedidos)</td>
    <td width="25%">En desarrollo <strong>(DEV)</strong>, staging <strong>(STG)</strong> y producción <strong>(PROD)</strong></td>
  </tr>
  <tr>
    <th colspan="2" width="50%">Respuesta</th>
    <th colspan="2" width="50%">Medida de la Respuesta</th>
  </tr>
  <tr>
    <td colspan="2" width="50%">El pedido se registra de manera segura con validación de identidad activa, preservando la confidencialidad de la información del cliente y el historial de transacciones</td>
    <td colspan="2" width="50%">El <strong>100%</strong> de los pedidos deben quedar cifrados en tránsito y en reposo, sin exposición de datos sensibles</strong></td>
  </tr>
</table>