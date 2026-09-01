# Arquitectura del Ecosistema

> Descripcion general de los servicios, sus relaciones y como se comunican entre si.

---

## Mapa del Ecosistema
                                ┌─────────────────────────────────┐
                │      FLUX CORE BACKEND           │
                │   Laravel 10 | Multi-tenant      │
                │   OAuth2 Passport | PostgreSQL   │
                └─────────────┬───────────────────┘
                              │
          ┌───────────────────┼───────────────────┐
          │                   │                   │
┌─────────▼────────┐ ┌────────▼────────┐ ┌───────▼──────────┐
│ flux-core-       │ │ flux-concilia-  │ │  GT COLOMBIA     │
│ frontend         │ │ tion-backend    │ │  CORE            │
│ (5 apps React)   │ │ Laravel 7       │ │  (27+ modulos)   │
└──────────────────┘ └─────────────────┘ └───────┬──────────┘
                                                  │
                ┌─────────────────────────────────┤
                │                                 │
      ┌─────────▼────────┐             ┌─────────▼────────┐
      │  GT COLOMBIA CCO │             │  GT COLOMBIA     │
      │  (Credibanco, QR,│             │  INDIRECTOS      │
      │  BREB, Riesgos)  │             │  (Bancolombia +  │
      └─────────┬────────┘             │  Bancoomeva)     │
                │                      └──────────────────┘
      ┌─────────▼────────┐
      │  KV CCO          │
      │  (Llaves CCO,    │
      │   AES Plan B)    │
      └──────────────────┘



---

## Servicios por Categoria

### Gestion de Llaves Criptograficas

| Servicio | Puerto | Proposito |
|---|---|---|
| kv-core-key-service | 8080 | Llaves ACH/CRB/SRV con Eureka y Config Server |
| kv-cco-key-service | 9097 | Llaves especializadas para CCO, AES Plan B |

### Integracion Bancaria

| Servicio | Puerto | Proposito |
|---|---|---|
| ach-integration-service | 8080 | Pagos ACH Colombia, ISO 20022, SFTP |
| gt-colombia-indirectos | 8080 | Bancolombia + Bancoomeva via OAuth2 |
| gt-colombia-cco | 8080 | Credibanco, QR, BREB, Riesgos CCO |

### Infraestructura

| Servicio | Puerto | Proposito |
|---|---|---|
| gt-config-server | 8888 | Spring Cloud Config Server centralizado |
| gt-eureka-server | 8761 | Service Discovery para microservicios |
| SonarQube | 9000 | Analisis de calidad de codigo |

### Plataforma Flux

| Servicio | Puerto | Proposito |
|---|---|---|
| flux-core-backend | 8080 | API REST principal, multi-tenant |
| flux-conciliation-backend | 8000 | API conciliacion bancaria |
| flux-core-frontend | 8080 | Monorepo 5 apps React |
| flux-conciliation-frontend | 8080 | Frontend fluXOne Conciliador |

### Web / Frontend SPI

| Servicio | Puerto | Proposito |
|---|---|---|
| spi-web | 80 | Aplicacion web SPI (Nginx) |
| spi-base-front-end | 4200 | Frontend base SPI (Angular 16 + Ionic) |

---

## Redes Docker
gt-colombia-backend-gt-colombia-core_default
└── Todos los microservicios GT Colombia se conectan a esta red
├── ach-integration-service
├── gt-colombia-cco
├── gt-colombia-indirectos
├── kv-cco-key-service
└── kv-core-key-service



---

## Orden de Arranque

El orden es critico — si un servicio arranca antes que sus dependencias, falla:
Paso 1: gt-config-server (puerto 8888)
└── Todos los microservicios necesitan Config Server al iniciar

Paso 2: gt-eureka-server (puerto 8761)
└── Service Discovery para kv-core y otros microservicios

Paso 3: kv-cco-key-service (puerto 9097)
└── Los webhooks de Credibanco apuntan a este servicio

Paso 4: kv-core-key-service (puerto 8080)
└── Gestion de llaves ACH/CRB/SRV

Paso 5: Servicios de negocio
├── ach-integration-service
├── gt-colombia-cco
└── gt-colombia-indirectos

Paso 6: Frontends y Web
├── spi-web
└── spi-base-front-end


---

## Variables de Entorno Comunes

Todos los microservicios que participan en la arquitectura deben tener:

```env
# Config Server
SPRING_CLOUD_CONFIG_URI=http://gt-config-server:8888

# Eureka
EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/
SPRING_APPLICATION_NAME=nombre-del-servicio

# Perfil
SPRING_PROFILES_ACTIVE=dev|staging|prod
```

---

*[[Home]] | [[Convenciones]] | [[Despliegue]] | [[Seguridad]] | [[Pendientes]]*