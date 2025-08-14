# Restricciones de negocio y tecnología
### De negocio

* Operación multi-país (CO/PE/EC/MX) con 25 CD, cadena de frío y 5,500 SKUs (en crecimiento). 

* KPIs no negociables: crecimiento (≥10% ingresos), clientes (+5%/año), pedidos (+12%/año), satisfacción ≥90%. 

* Plazo fijo: 8 semanas arquitectura + 8 semanas desarrollo MVP; equipo máximo 4 arquitectos y 4 devs; fecha de demo no movible (fin de semana 16). 

* El prototipo debe cubrir un mínimo funcional (web + móvil) claramente definido (proveedores/productos, planes de venta, inventarios y rutas; en móvil: visitas, pedidos con inventario real, procesamiento de video y recomendación; clientes: registro, pedido, estados, entregas). 

### Tecnológicas (SLOs/SLA/escala e integración)

* Disponibilidad 7×24×365; objetivo ≥99.95% mensual; tolerancia a fallos y zero-downtime. 

* Rendimiento: localizar producto <1 s; estado de pedido <1 s; ETA de pedido <2 s; ruteo ≤3 s (también se menciona ≤5 s para 20 camiones); tracking camiones ≤500 ms; carga de catálogos <3 s; ventas 100 pedidos/min (picos 400 durante 1 h). 

* Escalabilidad: 100 usuarios concurrentes por país (picos 400 totales); autoescalado horizontal; sharding geográfico de BD. 

* Integración: app móvil (iOS/Android), IoT de temperatura, sistemas regulatorios y bancarios. 

* Seguridad: MFA, cifrado de datos sensibles, auditoría completa, alertas en <2 s, DR <6 h. 

* Evolución: cambiar algoritmos (rutas/compras/recomendación) en ventanas acotadas (≤20–30 hh; reglas sanitarias/tributarias ≤10 hh). 

* Idioma/UX: interfaz multi-idioma (ES/EN) y diseño para uso en campo. 

Aunque para el proyecto se da libertad tecnológica para el stack a usar, adicionalmente se fija restricciones duras en SLA/SLO, disponibilidad, seguridad, integración y plazo/equipo. Eso condiciona fuertemente las tácticas arquitecturales a usar en los próximos apartados.
