# KV CCO — Key Value CCO

> Servicio de gestion de llaves criptograficas para el sistema CCO (Camara de Compensacion).

| Campo | Detalle |
|---|---|
| **Repositorio** | [gt-colombia-kv-gt-colombia-kv-cco](https://github.com/karpay-praxis/gt-colombia-kv-gt-colombia-kv-cco) |
| **CONTEXT.md** | [Ver documentacion completa](https://github.com/karpay-praxis/gt-colombia-kv-gt-colombia-kv-cco/blob/main/CONTEXT.md) |
| **Tech** | Java 17, Spring Boot 3.x, Maven multi-modulo, PostgreSQL, Docker |
| **Rama principal** | `main` |
| **Puerto** | 9097 |
| **Estado** | ⚠️ En estabilizacion — TODO prod pendiente |

---

## Descripcion

Servicio de gestion del ciclo de vida de llaves criptograficas para el sistema CCO
colombiano. Implementa encriptacion AES Plan B para proteger llaves sensibles en base
de datos. Expone webhooks que Credibanco usa para notificaciones de eventos de llaves.

---

## Modulos

| Modulo | Descripcion |
|---|---|
| `key-commons-dto` | DTOs compartidos reutilizables |
| `key-model` | Entidades JPA y anotacion custom `@FinancialInstitutionClearingSystemFlowEntity` |
| `key-service` | Logica de negocio, endpoints REST y encriptacion AES |

---

## Funcionalidades Principales

| Funcionalidad | Estado |
|---|---|
| CRUD de llaves criptograficas | ✅ Implementado |
| Activacion y revocacion de llaves | ✅ Implementado |
| Rotacion de llaves | ✅ Implementado |
| Gestion de acuerdos de intercambio | ✅ Implementado |
| Plantillas de acuerdo | ✅ Implementado |
| Encriptacion AES Plan B | ✅ Implementado (agosto 2026) |
| Anotacion FinancialInstitutionClearingSystemFlowEntity | ✅ Implementado |
| Analisis de calidad con SonarQube | ✅ Implementado |

---

## Ciclo de Vida de una Llave
CREATED → PENDING → ACTIVE → EXPIRED → REVOKED
↓
REPLACED

---

## Alertas de Seguridad

> ⚠️ **TODO cambiar en prod** — commit `c72fce2` tiene configuracion pendiente
> de ajustar antes del despliegue a produccion. Escalar al arquitecto.

> ⚠️ **Llave maestra AES** — nunca debe commitearse. Gestionarla exclusivamente
> via variables de entorno o KMS externo.

---

## Pendientes

- [ ] Resolver TODO cambiar en prod (commit `c72fce2`) — **URGENTE**
- [ ] Documentar proceso de rotacion de llave maestra AES
- [ ] Agregar tests unitarios del servicio AES
- [ ] Configurar Swagger/OpenAPI

---

*[[Home]] | [[Karpay-ACH-Integration-Service]] | [[Karpay-KV-Core]]*