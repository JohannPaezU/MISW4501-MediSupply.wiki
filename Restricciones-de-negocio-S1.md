# Restricciones de Negocio


<table style="width:100%; border-collapse: collapse;">
  <tr>
    <th colspan="2" style="text-align:center; background-color:#0b0b28; color:white; padding:8px; border:1px solid #ddd;">
      Restricción de Negocio
    </th>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="width:40%; padding:8px; border:1px solid #ddd;"><strong>Descripción de la restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">El sistema debe soportar el crecimiento proyectado de la compañía por los próximos 5 años.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Usuario que expresa esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Junta Directiva / Alta Gerencia</td>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="padding:8px; border:1px solid #ddd;"><strong>Justificación para esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">La estrategia de la compañía busca asegurar escalabilidad en los canales digitales (web y móvil) para acompañar el aumento proyectado de clientes y ventas. Si la arquitectura no soporta este crecimiento, el sistema podría volverse obsoleto antes de recuperar la inversión.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Cómo considera que pueda afectar la arquitectura del sistema esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">
      <ul style="margin:0; padding-left:20px;">
        <li>Diseño escalable y modular, preparado para crecimiento gradual en usuarios y transacciones.</li>
        <li>Uso de infraestructura en la nube con autoescalado y balanceo de carga.</li>
        <li>Necesidad de monitorización continua y métricas de desempeño.</li>
        <li>Incremento en costos de operación debido a la infraestructura requerida.</li>
      </ul>
    </td>
  </tr>
</table>

<br>
<br>

<table style="width:100%; border-collapse: collapse;">
  <tr>
    <th colspan="2" style="text-align:center; background-color:#0b0b28; color:white; padding:8px; border:1px solid #ddd;">
      Restricción de Negocio
    </th>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="width:40%; padding:8px; border:1px solid #ddd;"><strong>Descripción de la restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">El sistema debe garantizar altos niveles de seguridad y cumplimiento normativo.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Usuario que expresa esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Director del Departamento de Seguridad de la Información</td>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="padding:8px; border:1px solid #ddd;"><strong>Justificación para esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">La compañia maneja información sensible de clientes institucionales y transacciones críticas, el incumplimiento normativo puede implicar sanciones legales, pérdida de reputación y reducción de confianza por parte de nuestros clientes.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Cómo considera que pueda afectar la arquitectura del sistema esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">
      <ul style="margin:0; padding-left:20px;">
        <li>Inclusión obligatoria de controles de seguridad avanzados.</li>
        <li>Uso de servicios de cifrado, identidad y auditoría que pueden aumentar la complejidad técnica.</li>
        <li>Limitaciones de integración con sistemas que no soportan estándares modernos de seguridad.</li>
        <li>Incrementos en costos operativos por licenciamiento y cumplimiento.</li>
        <li>Incremento en costos de operación debido a la infraestructura requerida.</li>
      </ul>
    </td>
  </tr>
</table>