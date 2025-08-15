# Requisitos de Calidad


<table style="width:100%; border-collapse: collapse;">
  <tr>
    <th colspan="2" style="text-align:center; background-color:#0b0b28; color:white; padding:8px; border:1px solid #ddd;">
      Requisito de Calidad (Desempeño)
    </th>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="width:40%; padding:8px; border:1px solid #ddd;"><strong>Fuente</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Usuario comercial</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Estímulo</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Consulta el inventario en tiempo real desde la aplicación móvil.</td>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="padding:8px; border:1px solid #ddd;"><strong>Artefacto</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Sistema (módulo de inventario).</td>
  </tr>
  <td style="padding:8px; border:1px solid #ddd;"><strong>Respuesta</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">El sistema devuelve la disponibilidad de productos y calcula la fecha estimada de entrega.</td>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="padding:8px; border:1px solid #ddd;"><strong>Medida de la Respuesta</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">En 2 segundos o menos (≤ 2 segundos).</td>
  </tr>
  <td style="padding:8px; border:1px solid #ddd;"><strong>Ambiente</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">En operación normal, con conexión estable a internet.</td>
  </tr>  
</table>

<br>
<br>

<table style="width:100%; border-collapse: collapse;">
  <tr>
    <th colspan="2" style="text-align:center; background-color:#0b0b28; color:white; padding:8px; border:1px solid #ddd;">
      Requisito de Calidad (Seguridad)
    </th>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="width:40%; padding:8px; border:1px solid #ddd;"><strong>Fuente</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Cliente institucional.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Estímulo</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Intenta ingresar al sistema móvil o web para gestionar pedidos.</td>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="padding:8px; border:1px solid #ddd;"><strong>Artefacto</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Sistema (módulo de autenticación).</td>
  </tr>
  <td style="padding:8px; border:1px solid #ddd;"><strong>Respuesta</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Se valida la identidad con credenciales seguras y autenticación multifactor (MFA), garantizando además el cifrado de la sesión y protección de datos.</td>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="padding:8px; border:1px solid #ddd;"><strong>Medida de la Respuesta</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">El 100% de los intentos de acceso deben cumplir con MFA y cifrado en tránsito.</td>
  </tr>
  <td style="padding:8px; border:1px solid #ddd;"><strong>Ambiente</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">En operación normal y bajo intentos de acceso legítimos.</td>
  </tr>  
</table>