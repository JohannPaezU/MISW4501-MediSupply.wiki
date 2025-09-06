## 🚀 Razonamiento y patrones para diseñar el modelo de componentes
#### 💡 Disponibilidad

| **Táctica aplicada** | **Consiste en** | **Razonamiento sobre las decisiones de arquitectura** |
|-----------------------|-------------------------------|-------------------------------------------------------|
| **#1: Detección de fallas (Monitor)** | • Un componente dedicado (Monitor) que recibe los estados y eventos operativos de los demás servicios.<br>• No interviene en el negocio: solo observa y registra; su única función es visibilidad y alerta. | • **Observabilidad centralizada:** Concentrar en un único componente la recolección de estados reduce la dispersión de métricas y agiliza el diagnóstico.<br>• **No intrusivo:** El Monitor consume sin acoplarse a los flujos; así no agrega latencia ni se convierte en cuello de botella.<br>• **Continuidad de información:** Al llegarle los eventos por un canal común, se facilita reconstruir el contexto (qué falló, cuándo y en qué dominio) y acortar el tiempo de recuperación.<br>• **Gobernanza operativa:** Un solo punto para generar alertas y tableros facilita acordar umbrales y reglas de notificación a operación. |
| **#2: Múltiples copias de computación (manejo de recursos)** | • Varias réplicas de la base de datos (primaria y secundarias) distribuidas en distintos nodos.<br>• La base de datos primaria recibe las escrituras; las réplicas asumen funciones de solo lectura o pueden ser promovidas a primarias en caso de falla. | • **Alta disponibilidad:** Una réplica puede ser promovida a primaria ante una caída, reduciendo el tiempo de inactividad.<br>• **Distribución de carga:** Consultas de lectura se redirigen a las réplicas, reduciendo presión sobre la instancia principal.<br>• **Escalabilidad horizontal:** Agregar nuevas réplicas permite crecer en capacidad sin modificar la lógica de los servicios consumidores. |

#### 💡 Seguridad
| **Táctica aplicada** | **Consiste en** | **Razonamiento sobre las decisiones de arquitectura** |
|-----------------------|-------------------------------|-------------------------------------------------------|
| **#1: Autenticación (Autenticar actores)** | • Los usuarios solicitan acceso al **Authorizator**, que emite un **Authorization Token**.<br>• El **API Gateway** valida el token antes de enrutar peticiones a los dominios internos. | • **Control en el perímetro:** El Gateway evita que tráfico no autenticado alcance servicios internos.<br>• **Separación de responsabilidades:** El Authorizator independiente permite escalar, auditar, rotar claves y cambiar políticas sin afectar el enrutamiento.<br>• **Política uniforme:** Un único punto de validación asegura reglas consistentes (expiración, scopes) en todo el ecosistema. |
| **#2: Certificación (Certificados digitales entre servicios)** | • El **API Gateway** solicita/recibe certificados del **Certificator**.<br>• Esos certificados habilitan confianza y cifrado en las comunicaciones internas. | • **Confianza de servicio a servicio:** Los certificados autentican componentes y previenen suplantación.<br>• **Ciclo de vida centralizado:** El Certificator estandariza emisión, renovación y revocación, reduciendo riesgos operativos y complejidad en cada dominio. |


***

## 🚀 Razonamiento y patrones para diseñar el modelo de despliegue
#### 💡 Seguridad

| **Táctica aplicada** | **Consiste en** | **Razonamiento sobre las decisiones de arquitectura** |
|-----------------------|-------------------------------|-------------------------------------------------------|
| #1: Resisitir Ataques (Autenticación)| • El Cloud Load Balancing y el API Gateway actúan como el perímetro de seguridad. <br><br>• El API Gateway delega el proceso de verificación de identidad a un servicio centralizado (Identity Platform), que implementa el flujo estándar OAuth2/OIDC. Ninguna petición no autenticada puede acceder a la lógica de negocio. | • Punto Único de Control (Perímetro): Centralizar la autenticación en el API Gateway asegura que se aplique una política de seguridad uniforme y obligatoria a todas las peticiones entrantes. Esto reduce la superficie de ataque y simplifica la auditoría.<br><br>• Separación de Responsabilidades: Los microservicios de negocio no necesitan implementar lógica de autenticación. Pueden confiar en que cualquier petición que reciben ya ha sido verificada, lo que reduce la complejidad y el riesgo de errores de implementación de seguridad en cada servicio.|
| **#2: Múltiples copias de computación (manejo de recursos)** | • Varias réplicas de la base de datos (primaria y secundarias) distribuidas en distintos nodos.<br>• La base de datos primaria recibe las escrituras; las réplicas asumen funciones de solo lectura o pueden ser promovidas a primarias en caso de falla. | • **Alta disponibilidad:** Una réplica puede ser promovida a primaria ante una caída, reduciendo el tiempo de inactividad.<br>• **Distribución de carga:** Consultas de lectura se redirigen a las réplicas, reduciendo presión sobre la instancia principal.<br>• **Escalabilidad horizontal:** Agregar nuevas réplicas permite crecer en capacidad sin modificar la lógica de los servicios consumidores. |

#### 💡 Seguridad
| **Táctica aplicada** | **Consiste en** | **Razonamiento sobre las decisiones de arquitectura** |
|-----------------------|-------------------------------|-------------------------------------------------------|
| **#1: Autenticación (Autenticar actores)** | • Los usuarios solicitan acceso al **Authorizator**, que emite un **Authorization Token**.<br>• El **API Gateway** valida el token antes de enrutar peticiones a los dominios internos. | • **Control en el perímetro:** El Gateway evita que tráfico no autenticado alcance servicios internos.<br>• **Separación de responsabilidades:** El Authorizator independiente permite escalar, auditar, rotar claves y cambiar políticas sin afectar el enrutamiento.<br>• **Política uniforme:** Un único punto de validación asegura reglas consistentes (expiración, scopes) en todo el ecosistema. |
| **#2: Certificación (Certificados digitales entre servicios)** | • El **API Gateway** solicita/recibe certificados del **Certificator**.<br>• Esos certificados habilitan confianza y cifrado en las comunicaciones internas. | • **Confianza de servicio a servicio:** Los certificados autentican componentes y previenen suplantación.<br>• **Ciclo de vida centralizado:** El Certificator estandariza emisión, renovación y revocación, reduciendo riesgos operativos y complejidad en cada dominio. |


***

Julian