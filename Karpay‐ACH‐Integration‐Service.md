# ACH Integration Service

> Servicio de integracion con el sistema ACH Colombia para pagos interbancarios.

| Campo | Detalle |
|---|---|
| **Repositorio** | [ach-integration-service](https://github.com/karpay-praxis/ach-integration-service-) |
| **CONTEXT.md** | [Ver documentacion completa](https://github.com/karpay-praxis/ach-integration-service-/blob/main/CONTEXT.md) |
| **Tech** | Java 17, Spring Boot 3.x, Maven, MySQL, Docker |
| **Rama principal** | `main` |
| **Puerto** | 8080 |
| **Estado** | ✅ Estable |

---

## Descripcion

Servicio backend que gestiona la comunicacion entre la plataforma Karpay y el sistema
ACH Colombia. Procesa pagos interbancarios mediante el estandar de mensajeria ISO 20022,
transfiere archivos via SFTP y gestiona el ciclo de vida completo de transacciones ACH.

---

## Funcionalidades Principales

| Funcionalidad | Estado |
|---|---|
| Autenticacion OAuth2 con ACH Colombia | ✅ Implementado |
| Procesamiento de pagos interbancarios | ✅ Implementado |
| Generacion de mensajes ISO 20022 (pacs.008, pain.001) | ✅ Implementado |
| Procesamiento de respuestas ACH (pacs.002, pacs.004) | ✅ Implementado |
| Consulta y listado de transacciones | ✅ Implementado |
| Cancelacion de transacciones | ✅ Implementado |
| Integracion con red Docker core | ✅ Implementado |
| Health check del servicio | ✅ Implementado |

---

## Estructura de Modulos
ach-integration-service/
├── src/ # Codigo fuente Java
├── .env.example # Referencia de variables de entorno
├── docker-compose.yml # Orquestacion Docker
├── Dockerfile # Imagen Docker (eclipse-temurin:17)
└── pom.xml # Dependencias Maven

---

## Variables de Entorno Requeridas

```env
PORT=8080
DB_HOST=localhost
DB_PORT=3306
DB_NAME=karpay_ach_db
DB_USERNAME=admin
DB_PASSWORD=change-me
ACH_BASE_URL=https://bank.apihub.crt.achcolombia.com.co/ach/bk/v1
ACH_CLIENT_ID=your-client-id
ACH_CLIENT_SECRET=your-client-secret
ACH_API_KEY=your-api-key
```

---

## Pendientes

- [ ] Configurar Swagger/OpenAPI para documentacion de endpoints
- [ ] Agregar tests unitarios del parser ISO 20022
- [ ] Implementar retry automatico para archivos SFTP fallidos

---

*[[Home]] | [[Karpay-KV-CCO]] | [[Karpay-GT-Colombia-Core]]*