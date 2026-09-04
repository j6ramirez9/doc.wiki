# GT Colombia CCO — Credibanco / CCO

> 8 modulos especializados: Credibanco, QR, BREB, encriptacion, riesgos CCO y conciliacion.

| Campo | Detalle |
|---|---|
| **Repositorio** | [gt-colombia-backend-gt-colombia-cco](https://github.com/karpay-praxis/gt-colombia-backend-gt-colombia-cco) |
| **CONTEXT.md** | [Ver documentacion completa](https://github.com/karpay-praxis/gt-colombia-backend-gt-colombia-cco/blob/main/CONTEXT.md) |
| **Tech** | Java 17, Spring Boot 3.x, Maven multi-modulo, PostgreSQL, Docker, SonarQube |
| **Rama principal** | `main` |
| **Puerto** | 8080 |
| **Estado** | ⚠️ En desarrollo activo — TODO prod pendiente |

---

## Descripcion

Repositorio multi-modulo que centraliza todas las integraciones con Credibanco y el
sistema CCO colombiano. Incluye pagos QR, conciliacion BREB, proxy y mapper de
Credibanco, encriptacion de configuracion y gestion de riesgos CCO.

---

## Modulos

| Modulo | Descripcion |
|---|---|
| `credibanco-integration` | Integracion OAuth2 con credenciales dinamicas y webhooks |
| `credibanco-mapper` | Transformacion de modelos entre formato interno y Credibanco |
| `credibanco-proxy-server` | Proxy transparente hacia la API de Credibanco |
| `gt-cco-qr-service` | Generacion y procesamiento de pagos QR estandar CCO |
| `gt-breb-conciliacion` | Motor de conciliacion BREB |
| `gt-breb-conciliacion-dashboard` | API REST del dashboard de conciliacion |
| `gt-cco-encryption-config` | Encriptacion de configuracion sensible CCO |
| `cco-riesgos` | Gestion de riesgos CCO (en desarrollo activo) |

---

## Funcionalidades Principales

| Funcionalidad | Estado |
|---|---|
| Autenticacion OAuth2 Credibanco (credenciales dinamicas) | ✅ Implementado |
| Proxy transparente hacia Credibanco | ✅ Implementado |
| Transformacion de modelos Credibanco | ✅ Implementado |
| Webhooks Credibanco → kv-cco-key-service:9097 | ✅ Implementado |
| Pagos QR estandar CCO | ✅ Implementado |
| Conciliacion BREB | ✅ Implementado |
| Dashboard de conciliacion BREB | ✅ Implementado |
| Encriptacion de configuracion CCO | ✅ Implementado |
| Gestion de riesgos CCO | 🔄 En desarrollo |

---

## Flujo QR
 * POST /qr/generate → Genera QR con datos del pago.
* Pagador escanea QR con app bancaria.
* POST /qr/pay → Procesa el pago.
* Webhook notifica al comercio del resultado.
* GET /qr/{id}/status → Consultar estado.

## Flujo Conciliacion BREB
* Descarga archivo de conciliacion del CCO
* Parsea registros del archivo
* Compara contra transacciones internas
* Clasifica: conciliado / diferencia / faltante
* Genera reporte disponible en el dashboard

---

## Alertas

> ⚠️ **TODO cambiar en prod** — commit `c726d9a` tiene configuracion
> pendiente antes del despliegue a produccion.

> ⚠️ **URL webhook actualizada** — agosto 2026 apunta a
> `http://kv-cco-key-service:9097`. Verificar que el servicio este corriendo.

---

## Pendientes

- [ ] Resolver TODO cambiar en prod (commit `c726d9a`) — **URGENTE**
- [ ] Completar modulo cco-riesgos
- [ ] Corregir encoding roto en README.md
- [ ] Configurar Swagger/OpenAPI para los 8 modulos
- [ ] Crear diagrama de arquitectura de los 8 modulos

---

*[[Home]] | [[Karpay-GT-Colombia-Core]] | [[Karpay-GT-Colombia-Indirectos]]*