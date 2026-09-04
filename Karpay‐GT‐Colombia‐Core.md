# GT Colombia Core — Backend Core

> Backend core del ecosistema GT Colombia. Provee la red Docker compartida y servicios base.

| Campo | Detalle |
|---|---|
| **Repositorio** | [gt-colombia-backend-gt-colombia-core](https://github.com/karpay-praxis/gt-colombia-backend-gt-colombia-core) |
| **CONTEXT.md** | ❌ Pendiente crear |
| **Tech** | Java 17, Spring Boot 3.4.5, Maven multi-modulo, MySQL, JaCoCo, Docker |
| **Rama principal** | `main` |
| **Estado** | ⚠️ Sin documentacion tecnica — CONTEXT.md pendiente |

---

## Descripcion

Backend core del ecosistema GT Colombia. Es el repositorio mas complejo del ecosistema
con 27+ modulos que incluyen servicios de pagos, conciliacion, identidad, webhooks,
gateway y simuladores. Provee ademas la red Docker externa que todos los microservicios
del ecosistema usan para comunicarse entre si.

---

## Modulos Activos

| Modulo | Descripcion |
|---|---|
| `gt-models` | Modelos de datos principales |
| `async-service` | Procesamiento de tareas asincronas |
| `connect-http-service` | Gestion de conexiones HTTP |
| `factory-service` | Patrones Factory para creacion de objetos |
| `notification-service` | Servicio de notificaciones |
| `pacs08creditor` | Procesamiento de mensajes pacs.008 (acreedor) |
| `qr-service` | Generacion y gestion de codigos QR |
| `gt-core-banking` | Logica de core bancario |
| `paymentReturn` | Gestion de devoluciones de pagos |
| `gt-config-server` | Spring Cloud Config Server centralizado |
| `gt-identity-provider` | Autenticacion y autorizacion de la API |
| `gt-dashboard` | Panel de control y monitoreo |
| `gt-payment-orders` | Ordenes de pago |
| `gt-security-business` | Logica de negocio de seguridad |
| `gt-webhook` | Gestion de webhooks externos |
| `gt-api-gateway` | API Gateway para enrutamiento de requests |

## Modulos Comentados (simuladores)

| Modulo | Descripcion |
|---|---|
| `pacs002` | Procesamiento de mensajes pacs.002 |
| `pacs009` | Procesamiento de mensajes pacs.009 |
| `payment-otp-service` | Generacion y validacion de OTP |
| `pacs002-simulator` | Simulador de mensajes pacs.002 |
| `pacs008-simulator` | Simulador de mensajes pacs.008 |
| `payment-return-simulator` | Simulador de devoluciones |
| `simulator-keys` | Simulador de gestion de llaves |
| `simulator-strategy` | Estrategias para simuladores |

---

## Red Docker del Ecosistema
gt-colombia-backend-gt-colombia-core_default
└── Todos los microservicios se conectan a esta red
├── ach-integration-service
├── gt-colombia-cco
├── gt-colombia-indirectos
├── kv-cco-key-service (puerto 9097)
└── kv-core-key-service (puerto 8080)


> **Importante:** Este servicio debe estar corriendo antes de levantar
> cualquier otro microservicio del ecosistema, ya que provee la red Docker compartida.

---

## Cambios Recientes

| Commit | Descripcion |
|---|---|
| `b76acce` | TODO cambiar en prod — pendiente resolver |
| `be6d8ab` | Mejora logging Feign para incluir URL, headers y body |
| `8c0ce4d` | Agregar paquete riesgos a Feign clients |
| `e32d851` | Actualizar URLs a DNS interno de Kubernetes |
| `b699832` | Agregar configuracion CRB |

---

## Alertas

> ⚠️ **TODO cambiar en prod** — commit `b76acce` tiene configuracion
> pendiente antes del despliegue a produccion.

> ❌ **CONTEXT.md no existe** — este es uno de los 2 repositorios criticos
> sin documentacion tecnica. Crear antes de la siguiente sesion.

---

## Pendientes

- [ ] Crear CONTEXT.md — **CRITICO**
- [ ] Resolver TODO cambiar en prod (commit `b76acce`) — **URGENTE**
- [ ] Documentar cada modulo activo con su proposito y endpoints
- [ ] Configurar Swagger/OpenAPI
- [ ] Crear diagrama de arquitectura de los 27+ modulos

---

*[[Home]] | [[Karpay-KV-Core]] | [[Karpay-GT-Colombia-CCO]]*