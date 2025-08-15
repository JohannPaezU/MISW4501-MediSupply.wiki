# Restricciones de Tecnología


<table style="width:100%; border-collapse: collapse;">
  <tr>
    <th colspan="2" style="text-align:center; background-color:#0b0b28; color:white; padding:8px; border:1px solid #ddd;">
      Restricción de Tecnología
    </th>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="width:40%; padding:8px; border:1px solid #ddd;"><strong>Descripción de la restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">El sistema debe implementar autenticación multifactor (MFA) y cifrado de datos en tránsito y en reposo.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Usuario que expresa esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Director de Tecnología</td>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="padding:8px; border:1px solid #ddd;"><strong>Justificación para esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Debido al manejo de datos sensibles de clientes institucionales y transacciones comerciales, es obligatorio cumplir con estándares de seguridad que garanticen confidencialidad, integridad y disponibilidad. La falta de MFA y cifrado podría generar brechas de seguridad y sanciones regulatorias.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Cómo considera que pueda afectar la arquitectura del sistema esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">
      <ul style="margin:0; padding-left:20px;">
        <li>Inclusión de un servicio de gestión de identidad (IAM) robusto y centralizado.</li>
        <li>Necesidad de integrar librerías de cifrado en todos los puntos de persistencia y comunicación.</li>
        <li>Posible impacto en el rendimiento por el cifrado / descifrado de la información.</li>
        <li>Compatibilidad limitada con sistemas legados que no soporten MFA.</li>
      </ul>
    </td>
  </tr>
</table>

<br>
<br>

<table style="width:100%; border-collapse: collapse;">
  <tr>
    <th colspan="2" style="text-align:center; background-color:#0b0b28; color:white; padding:8px; border:1px solid #ddd;">
      Restricción de Tecnología
    </th>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="width:40%; padding:8px; border:1px solid #ddd;"><strong>Descripción de la restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">El equipo de trabajo no podrá ser de más de 4 personas.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Usuario que expresa esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Director de Tecnología</td>
  </tr>
  <tr style="background-color:#f2f2f2;">
    <td style="padding:8px; border:1px solid #ddd;"><strong>Justificación para esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">Según lo establecido en el plan, el equipo será muy reducido, lo que implica optimizar recursos humanos. Un equipo limitado obliga a elegir tecnologías con bajo costo de mantenimiento, alta automatización y buena curva de aprendizaje.</td>
  </tr>
  <tr>
    <td style="padding:8px; border:1px solid #ddd;"><strong>Cómo considera que pueda afectar la arquitectura del sistema esta restricción</strong></td>
    <td style="padding:8px; border:1px solid #ddd;">
      <ul style="margin:0; padding-left:20px;">
        <li>Fuerte priorización de tecnologías low-code/no-code o frameworks con alta productividad.</li>
        <li>Necesidad de automatización en CI/CD, monitoreo y despliegue para reducir carga operativa.</li>
        <li>Menor capacidad para dar soporte a arquitecturas demasiado complejas.</li>
        <li>Riesgo de cuellos de botella en soporte y evolución del sistema si crece más rápido de lo previsto.</li>
      </ul>
    </td>
  </tr>
</table>