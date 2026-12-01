# ⚡ SmartLogix

Plataforma de gestión logística para PyMEs: administra **pedidos, inventario, envíos y usuarios** de forma centralizada, segura y trazable.
Proyecto de la asignatura **DSY1107 – Desarrollo Cloud Native I** (Evaluación Final Transversal).

- **Autor:** Rodrigo Concha · Sección DSY1107_007D · Docente: Claudio Gálvez
- **Repositorio:** https://github.com/Rodrigo-ACR/SmartLogix_Cloud

## Arquitectura

```
Frontend Vue 3 + MSAL ──► API Gateway (AWS, JWT authorizer) ──► BFF (8085)
                                                                  │
        ┌───────────────┬──────────────┬──────────────┬───────────┴──────────┐
   Inventario (8091) Pedidos (8092) Envíos (8093) Usuarios (8094)   rabbitadmin (8095) / kafkaadmin (8096)
        │                    │               │              │
        └──────── RabbitMQ (clúster 2 nodos) ── Kafka (3 Zookeeper + 3 brokers) ───────┘
                     │
              PostgreSQL por microservicio · Eureka (8761)
```

| Capa | Tecnología |
|---|---|
| Frontend | Vue 3 + Vite, login con MSAL (OAuth 2.0 / OpenID Connect) |
| Identidad (IDaaS) | Microsoft Entra ID (tenant "Evaluacion SmartLogix") |
| API Manager | AWS API Gateway (HTTP API) con JWT authorizer `AzureAD-JWT` |
| Backend | Spring Boot 3.5 · Java 21 · BFF + 4 microservicios + 2 administradores |
| Mensajería | RabbitMQ 3.13 (clúster de 2 nodos) y Apache Kafka (3 Zookeeper, 3 brokers) |
| Datos | PostgreSQL en contenedores (uno por microservicio) |
| Infraestructura | AWS EC2 + Elastic IP, aprovisionado con Terraform, Docker Compose, Nginx |

## Seguridad (JWT extremo a extremo)

1. El usuario inicia sesión en el frontend con **Entra ID** (OAuth 2.0 / OIDC, Authorization Code + PKCE) y recibe un JWT.
2. El frontend envía todas las llamadas `/api/*` al **API Gateway** con `Authorization: Bearer <JWT>`.
3. El gateway valida emisor y audiencia: **sin token o con token inválido → 401**, con token válido → 200 y reenvío al BFF.
4. Los microservicios vuelven a validar el JWT con su propio filtro de seguridad.
5. La ruta `OPTIONS /{proxy+}` no lleva autorizador para permitir el preflight de CORS.

## Mensajería

### RabbitMQ
- Clúster de **2 nodos** (`rabbitmq1`, `rabbitmq2`), consola de administración en el puerto 15672.
- **3 colas** de negocio (pedidos, envíos, usuarios), cada una con su **DLQ** (los mensajes fallidos se redirigen y se registran en logs).
- Exchanges de tipo **direct** y **topic** con sus bindings.
- Microservicio **rabbitadmin** (8095): crea y elimina colas, exchanges y bindings.

### Kafka
- **3 Zookeeper** (quórum de mayoría) y **3 brokers**; factor de replicación 3, `min.insync.replicas=2`, productor con `acks=all` e idempotencia.
- Tópicos de negocio con **3 particiones y 3 réplicas** cada uno, más su DLT:
  - `smartlogix.pedidos.eventos` — `cleanup.policy=delete`, retención 7 días.
  - `smartlogix.logistica.eventos` — `cleanup.policy=compact,delete`, retención 3 días.
  - `*.DLT` — retención 30 días.
- Consumer groups (3 miembros cada uno): `inventario-pedidos-grp`, `envios-pedidos-grp`, `pedidos-logistica-grp`, `usuarios-alertas-grp`.
- Manejo de errores: reintentos con backoff exponencial (1/2/4 s) y envío a DLT; idempotencia por `eventId`.
- **Kafka-UI** (puerto 8081) para administrar brokers, tópicos y consumer groups.
- Microservicio **kafkaadmin** (8096): crea, modifica y elimina tópicos y sus configuraciones.

Flujo de eventos: Pedidos publica `PEDIDO_CREADO` / `PEDIDO_ESTADO_CAMBIADO` → Inventario (repone stock al rechazar, publica `STOCK_BAJO`) y Envíos (crea el envío al aprobar, publica `ENVIO_CREADO`) → Pedidos (seguimiento) y Usuarios (alerta a administradores).

## Requisitos

- Docker Desktop (o Docker + Docker Compose en el servidor)
- Java 21 y Maven (compilar los microservicios)
- Node.js 22+ (desarrollo del frontend)
- Terraform y credenciales de AWS (solo para desplegar la infraestructura)

## Levantar el sistema completo

En PowerShell, desde la raíz del proyecto:

```powershell
# Compila y levanta todo (ver "Para levantar proyecto Completo.txt")
foreach ($s in "usuarios","pedidos","inventario","envios","bff","eureka-server","rabbitadmin","kafkaadmin") {
  cd $s; mvn clean package -DskipTests; cd ..
}
docker-compose up --build -d
docker ps
```

## Puertos

| Servicio | Puerto |
|---|---|
| Frontend (Vite) / Nginx | 5173 / 80, 443 |
| BFF | 8085 |
| Inventario / Pedidos / Envíos / Usuarios | 8091 / 8092 / 8093 / 8094 |
| rabbitadmin / kafkaadmin | 8095 / 8096 |
| Consola RabbitMQ (nodo 1 / nodo 2) | 15672 / 15673 |
| Kafka-UI | 8081 |
| Eureka | 8761 |

Documentación Swagger de cada microservicio: `http://<host>:<puerto>/swagger-ui.html`.

## Despliegue en la nube (AWS)

La carpeta `Terraform/` crea la instancia EC2 (t3.large) con Elastic IP, los grupos de seguridad (incluye puertos de Kafka y RabbitMQ) y el API Gateway con su JWT authorizer.

```bash
cd Terraform
terraform init
terraform plan
terraform apply
```

> Los archivos `*.pem`, `*.tfstate`, `.env` y `terraform.tfvars` **no** se versionan (ver `.gitignore`).

## Estructura del proyecto

```
SmartLogix/
├── frontend/        # Vue 3 + Vite + MSAL (vistas de cliente, admin y demos EP1/EP2/EP3)
├── bff/             # Spring Boot — BFF, validación JWT, Circuit Breaker
├── inventario/      # Spring Boot — MS Inventario (RabbitMQ + Kafka)
├── pedidos/         # Spring Boot — MS Pedidos (RabbitMQ + Kafka)
├── envios/          # Spring Boot — MS Envíos (RabbitMQ + Kafka)
├── usuarios/        # Spring Boot — MS Usuarios (RabbitMQ + Kafka)
├── rabbitadmin/     # Spring Boot — administración de colas, exchanges y bindings
├── kafkaadmin/      # Spring Boot — administración de tópicos y configuración
├── eureka-server/   # Service discovery
├── nginx/           # Reverse proxy
├── Terraform/       # Infraestructura como código (EC2, Elastic IP, API Gateway)
└── docker-compose.yml  # App + clúster RabbitMQ + Zookeeper/Kafka + Kafka-UI
```
