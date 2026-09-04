# GT Colombia Profile — Perfil Organizacional

> Repositorio de convenciones, estrategia de branching y documentacion organizacional.

| Campo | Detalle |
|---|---|
| **Repositorio** | [gt-colombia-backend-gitlab-profile](https://github.com/karpay-praxis/gt-colombia-backend-gitlab-profile) |
| **CONTEXT.md** | [Ver documentacion completa](https://github.com/karpay-praxis/gt-colombia-backend-gitlab-profile/blob/main/CONTEXT.md) |
| **Tech** | Markdown, JSON |
| **Rama principal** | `main` |
| **Estado** | ✅ Vigente |

---

## Descripcion

Repositorio especial que no contiene codigo fuente sino documentacion organizacional
del ecosistema GT Colombia. Es la fuente de verdad para convenciones de trabajo en
equipo, estrategia de ramas y estandares de desarrollo. Es tambien el repositorio
donde vive esta Wiki.

---

## Contenido

| Archivo | Descripcion |
|---|---|
| `README.md` | Estrategia de branching y flujo de trabajo |
| `branching_strategy.json` | Estrategia de ramas en formato JSON |
| `gt-colombia-branches.png` | Diagrama visual de la estrategia de ramas |
| `CONTEXT.md` | Contexto tecnico y mapa del ecosistema |

---

## Funcionalidades Documentadas

| Funcionalidad | Estado |
|---|---|
| Estrategia de branching GitFlow | ✅ Documentado |
| Diagrama visual de ramas | ✅ Documentado |
| Conventional Commits | ✅ Documentado |
| Estandares de codigo Java | ✅ Documentado |
| Mapa del ecosistema de repositorios | ✅ Documentado |
| Convencion de puertos por servicio | ✅ Documentado |
| Orden de arranque del ecosistema | ✅ Documentado |
| Checklist de Pull Request | ✅ Documentado |

---

## Estrategia de Ramas (Resumen)
feature/* ──┐
fix/* ──→ develop ──→ stg ──→ main
hotfix/* ──→ main (emergencias)

| Rama | Proposito |
|---|---|
| `main` | Produccion |
| `develop` | Integracion de desarrollo |
| `stg` | Staging / pre-produccion |
| `feature/*` | Nuevas funcionalidades |
| `fix/*` | Correcciones de bugs |
| `hotfix/*` | Fixes urgentes en produccion |

---

## Convencion de Puertos

| Servicio | Puerto |
|---|---|
| Config Server | 8888 |
| Eureka Server | 8761 |
| kv-cco-key-service | 9097 |
| Microservicios generales | 8080 |
| SonarQube | 9000 |
| spi-web | 80 |
| spi-base-front-end | 4200 |

---

## Pendientes

- [ ] Agregar diagrama de arquitectura del ecosistema completo
- [ ] Documentar proceso de onboarding para nuevos desarrolladores
- [ ] Crear guia de contribucion para el ecosistema

---

*[[Home]] | [[Karpay-SPI-Base-Frontend]] | [[Flux-Core-Backend]]*