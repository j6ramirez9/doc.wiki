# Documentacion Tecnica — Ecosistema Karpay / GT Colombia / Flux

> Portal central de documentacion tecnica. Actualizado: Agosto 2026.
> **Equipo:** Karpay Praxis / Global Transactions

---

## Ecosistema Karpay — GT Colombia

| Repositorio | Descripcion | CONTEXT.md |
|---|---|---|
| ach-integration-service | Integracion ACH Colombia, ISO 20022, SFTP | [Ver documentacion](https://github.com/karpay-praxis/ach-integration-service-/blob/main/CONTEXT.md) |
| gt-colombia-kv-cco | Key Value CCO — Llaves criptograficas CCO, AES Plan B | [Ver documentacion](https://github.com/karpay-praxis/gt-colombia-kv-gt-colombia-kv-cco/blob/main/CONTEXT.md) |
| gt-colombia-kv-core | Key Value Core — Llaves ACH/CRB/SRV, Eureka, Config Server | [Ver documentacion](https://github.com/karpay-praxis/gt-colombia-kv-gt-colombia-kv-core/blob/main/CONTEXT.md) |
| gt-colombia-core | Backend Core GT Colombia (27+ modulos) | Pendiente crear |
| gt-colombia-cco | Backend CCO — Credibanco, QR, BREB, Riesgos | [Ver documentacion](https://github.com/karpay-praxis/gt-colombia-backend-gt-colombia-cco/blob/main/CONTEXT.md) |
| gt-colombia-indirectos | Integracion Bancolombia y Bancoomeva | [Ver documentacion](https://github.com/karpay-praxis/gt-colombia-backend-gt-colombia-indirectos/blob/main/CONTEXT.md) |
| spi-web | Aplicacion web SPI Colombia (Nginx) | [Ver documentacion](https://github.com/karpay-praxis/spi-web/blob/main/CONTEXT.md) |
| spi-base-front-end | Frontend base SPI Colombia | Pendiente crear |
| gt-colombia-gitlab-profile | Perfil organizacional, branching, convenciones | [Ver documentacion](https://github.com/karpay-praxis/gt-colombia-backend-gitlab-profile/blob/main/CONTEXT.md) |

---

## Ecosistema Flux

| Repositorio | Descripcion | CONTEXT.md |
|---|---|---|
| flux-core-backend | API REST principal Flux — Laravel 10, multi-tenant, OAuth2 | [Ver documentacion](https://github.com/josgarcia1997/flux-core-backend/blob/develop/CONTEXT.md) |
| flux-core-frontend | Monorepo frontend Flux — 5 apps React, RBAC, PIN, 2FA | [Ver documentacion](https://github.com/josgarcia1997/flux-core-frontend/blob/develop/CONTEXT.md) |
| flux-conciliation-backend | fluXOne Conciliador — Laravel 7, Sanctum, permisos | [Ver documentacion](https://github.com/josgarcia1997/flux-conciliation-backend/blob/feature/roles-permisos/CONTEXT.md) |
| flux-conciliation-frontend | fluXOne Conciliador — React, TanStack, wizard de permisos | [Ver documentacion](https://github.com/josgarcia1997/flux-conciliation-frontend/blob/feature/roles-permisos/CONTEXT.md) |

---

## Estado de Documentacion

| Estado | Significado |
|---|---|
| ✅ Vigente | Documento actualizado y alineado con el estado real del codigo |
| ⚠️ Desactualizado | Documento existe pero tiene informacion obsoleta |
| 🔄 Pendiente | Documento en revision o por crear |
| ❌ No existe | Documento critico faltante |

---

## Navegacion Rapida

- [[Arquitectura]] — Diagrama del ecosistema completo
- [[Convenciones]] — Branching strategy y estandares de codigo
- [[Despliegue]] — Orden de arranque y variables de entorno
- [[Seguridad]] — Credenciales pendientes y TODO en prod
- [[Pendientes]] — Plan de accion de documentacion

---

## Orden de Arranque del Ecosistema
Config Server (puerto 8888)
Eureka Server (puerto 8761)
kv-cco-key-service (puerto 9097)
kv-core-key-service (puerto 8080)
Servicios de negocio (ach-integration, gt-cco, gt-indirectos..
