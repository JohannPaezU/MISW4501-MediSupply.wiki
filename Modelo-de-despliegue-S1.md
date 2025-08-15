
## Principios de despliegue

* Cloud: Google Cloud Platform (GCP) multi-región.

* Contenerización: Docker + Kubernetes

* Balanceo y seguridad perimetral: Cloud Load Balancing + API Gateway.

* Resiliencia: alta disponibilidad, replicación cross-region, backup automático, DR < 6h.

* Desacoplamiento: microservicios escalados individualmente.

* Datos críticos: PostgreSQL  + Redis + Cloud Storage.

* Mensajería/eventos: Pub/Sub para asincronía y desacople.

* CI/CD: GitHub Actions

## Descripción de nodos
### Nodo: Cliente Web

* Tipo: Navegador (Angular 17)

* Rol: consumir APIs

### Nodo: Cliente Móvil

* Tipo: App nativa kotlin

* Rol: interactuar con APIs y Pub/Sub

### Nodo: CDN 

* Tipo: Cloud Storage + Cloud CDN.

* Rol: servir contenido estático

### Nodo: Load Balancer

* Tipo: Cloud Load Balancing.

* Rol: distribuir tráfico HTTPS a API Gateway

### Nodo: API Gateway

* Tipo: API Gateway GCP.

* Rol: punto único de entrada, autenticación OAuth2/OIDC, routing.

### Nodo: Kubernetes Cluster

* Rol: ejecutar contenedores de microservicios.

* Escalabilidad: Horizontal Pod Autoscaler (HPA) por servicio.

* Alta disponibilidad: nodos en ≥ 2 zonas.

MS:

* Ventas MS

* Inventarios MS

* Compras MS

* Logística & Ruteo MS

* IoT Telemetry MS

* Notificaciones MS

* Pagos Adapter


### Nodo: Pub/Sub

* Tipo: Google Pub/Sub.

* Rol: transporte de eventos de dominio

* Alta disponibilidad: gestionada por GCP.

### Nodo: Redis

* Tipo: Memorystore (Redis Cluster).

* Alta disponibilidad: cluster replicado multi-zona.

### Nodo: Base de datos

* Tipo: Cloud SQL PosgreSQL.

* Rol: almacenamiento transaccional por schema de microservicio.


### Nodo: Almacenamiento de objetos

* Tipo: Cloud Storage.

* Rol: evidencias, documentos regulatorios

* Acceso: Signed URLs.

### Nodo: Servicios externos

* Google Maps API 

* Pasarela de Pagos 

* Entidades regulatorias



## Diagrama:
![](https://github.com/user-attachments/assets/07875732-e136-4fc5-95c6-225e5e6fde1d)

Enlace en HD: https://github.com/user-attachments/assets/07875732-e136-4fc5-95c6-225e5e6fde1d