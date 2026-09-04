# GT Colombia Indirectos — Bancolombia / Bancoomeva

> Integracion con bancos indirectos: Bancolombia y Bancoomeva via OAuth2.

| Campo | Detalle |
|---|---|
| **Repositorio** | [gt-colombia-backend-gt-colombia-indirectos](https://github.com/karpay-praxis/gt-colombia-backend-gt-colombia-indirectos) |
| **CONTEXT.md** | [Ver documentacion completa](https://github.com/karpay-praxis/gt-colombia-backend-gt-colombia-indirectos/blob/main/CONTEXT.md) |
| **Tech** | Java 17, Spring Boot 3.x, Maven multi-modulo, Docker |
| **Rama principal** | `main` |
| **Puerto** | 8080 |
| **Estado** | ✅ Estable — fixes OAuth Bancoomeva aplicados |

---

## Descripcion

Servicio que intermedia operaciones financieras entre la plataforma Karpay y las APIs
bancarias de Bancolombia y Bancoomeva via OAuth2. Tiene un modulo orquestador central
que abstrae las diferencias entre bancos y delega al modulo correcto segun el banco destino.

---

## Modulos

| Modulo | Paquete base | Descripcion |
|---|---|---|
| Orquestador (raiz) | `com.globaltransactions.indirectos` | Punto de entrada unificado. Decide que banco usar. |
| `gt-ind-core-banking` | `com.praxis.globaltransactions.indirectos` | Integracion con Bancolombia |
| `indirect-core-banking` | `com.praxis.globaltransactions.corebaking` | Integracion con Bancoomeva |

---

## Funcionalidades Principales

| Funcionalidad | Banco | Estado |
|---|---|---|
| Orquestacion entre bancos | Ambos | ✅ Implementado |
| Autenticacion OAuth2 | Bancolombia | ✅ Implementado |
| Transferencias | Bancolombia | ✅ Implementado |
| Consulta de saldos | Bancolombia | ✅ Implementado |
| Autenticacion OAuth2 | Bancoomeva | ✅ Implementado (fix x9 agosto 2026) |
| Transferencias con precision decimal | Bancoomeva | ✅ Implementado (fix agosto 2026) |

---

## Fix Critico — Precision Decimal Bancoomeva

En agosto 2026 se corrigio un bug critico donde los montos de operaciones
generaban errores de redondeo al enviarse a Bancoomeva.

```java
// Correcto — BigDecimal con HALF_UP
BigDecimal monto = new BigDecimal("1500000.50");
BigDecimal formatted = monto.setScale(2, RoundingMode.HALF_UP);

// Incorrecto — double genera errores de precision
double monto = 1500000.50;
```

---

## Flujo de Orquestacion

Request entrante
↓
Orquestador identifica banco destino
↓
┌─────────────────┐ ┌──────────────────┐
│ Bancolombia │ o │ Bancoomeva │
│ gt-ind-core- │ │ indirect-core- │
│ banking │ │ banking │
└────────┬────────┘ └────────┬─────────┘
└──────────┬────────────┘
↓
Respuesta unificada

---

## Alertas

> ⚠️ **TODO cambiar en prod** — commit `ed2c865` tiene configuracion
> pendiente antes del despliegue a produccion.

---

## Pendientes

- [ ] Resolver TODO cambiar en prod (commit `ed2c865`)
- [ ] Corregir encoding roto en README.md
- [ ] Agregar modulo Bancoomeva al README.md
- [ ] Tests unitarios para modulo Bancoomeva
- [ ] Configurar Swagger/OpenAPI

---

*[[Home]] | [[Karpay-GT-Colombia-CCO]] | [[Karpay-SPI-Web]]*