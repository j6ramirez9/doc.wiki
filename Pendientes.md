# Pendientes de Documentacion

> Lista de acciones pendientes para completar la documentacion del ecosistema.
> Actualizado: Agosto 2026.

---

## Criticos — Hacer antes de implementar la Wiki oficial

| # | Accion | Repositorio | Responsable |
|---|---|---|---|
| 1 | Crear CONTEXT.md | gt-colombia-backend-gt-colombia-core | Dev Junior |
| 2 | Crear CONTEXT.md | spi-base-front-end | Dev Junior |
| 3 | Resolver TODO cambiar en prod | gt-colombia-kv-cco (commit `c72fce2`) | Dev Junior + Arquitecto |
| 4 | Resolver TODO cambiar en prod | gt-colombia-backend-gt-colombia-cco (commit `c726d9a`) | Dev Junior + Arquitecto |
| 5 | Rotar credencial hardcodeada en docker-compose.yml | ach-integration-service | Arquitecto |

---

## Alta Prioridad

| # | Accion | Repositorio | Responsable |
|---|---|---|---|
| 6 | Corregir encoding roto en README.md | gt-colombia-kv-cco | Dev Junior |
| 7 | Corregir encoding roto en README.md | gt-colombia-kv-core | Dev Junior |
| 8 | Corregir encoding roto en README.md | gt-colombia-backend-gt-colombia-cco | Dev Junior |
| 9 | Corregir encoding roto en README.md | gt-colombia-backend-gt-colombia-indirectos | Dev Junior |
| 10 | Actualizar README.md con modulo Bancoomeva | gt-colombia-backend-gt-colombia-indirectos | Dev Junior |
| 11 | Actualizar README.md con 8 modulos reales | gt-colombia-backend-gt-colombia-cco | Dev Junior |
| 12 | Actualizar README.md con Eureka y Config Server | gt-colombia-kv-core | Dev Junior |
| 13 | Documentar proceso de rotacion de llave AES | gt-colombia-kv-cco | Arquitecto |

---

## Media Prioridad

| # | Accion | Repositorio | Responsable |
|---|---|---|---|
| 14 | Configurar Swagger/OpenAPI | Todos los repos Java | Dev Junior + Arquitecto |
| 15 | Crear CHANGELOG.md | Todos los repos (excepto perfil) | Dev Junior |
| 16 | Crear diagrama de arquitectura CCO (8 modulos) | gt-colombia-backend-gt-colombia-cco | Arquitecto |
| 17 | Revisar y actualizar todos los README_DOCKER.md | Todos los repos | Dev Junior |
| 18 | Documentar contenido de carpeta CODE/ en spi-web | spi-web | Dev Junior |
| 19 | Revisar documentos en /docs/ del frontend | flux-core-frontend | Dev Junior |

---

## Estado General de CONTEXT.md por Repositorio

| Repositorio | CONTEXT.md | Listo para Wiki |
|---|---|---|
| ach-integration-service | ✅ Vigente | ✅ Si |
| gt-colombia-kv-cco | ✅ Vigente | ✅ Si |
| gt-colombia-backend-gt-colombia-core | ❌ No existe | ❌ No |
| gt-colombia-backend-gt-colombia-indirectos | ✅ Vigente | ✅ Si |
| gt-colombia-backend-gt-colombia-cco | ✅ Vigente | ✅ Si |
| spi-web | ✅ Vigente | ✅ Si |
| gt-colombia-kv-core | ✅ Vigente | ✅ Si |
| spi-base-front-end | ❌ No existe | ❌ No |
| gt-colombia-backend-gitlab-profile | ✅ Vigente | ✅ Si |
| flux-core-backend | ✅ Vigente | ✅ Si |
| flux-core-frontend | ✅ Vigente | ✅ Si |
| flux-conciliation-backend | ✅ Vigente | ✅ Si |
| flux-conciliation-frontend | ✅ Vigente | ✅ Si |

---

## Como Marcar un Pendiente como Resuelto

Cuando completes una tarea de esta lista:

1. Edita esta pagina en la Wiki.
2. Cambia el estado en la tabla correspondiente.
3. Agrega la fecha de resolucion en la columna de observaciones.
4. Actualiza el `CONTEXT.md` del repositorio afectado si aplica.

---

*[[Home]] | [[Arquitectura]] | [[Convenciones]] | [[Despliegue]] | [[Seguridad]]*