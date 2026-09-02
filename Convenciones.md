# Convenciones de Desarrollo

> Estandares y reglas que aplican a todos los repositorios del ecosistema Karpay / GT Colombia / Flux.

---

## Estrategia de Ramas (GitFlow)

### Ramas Principales

| Rama | Proposito | Protegida |
|---|---|---|
| `main` | Codigo en produccion | Si |
| `develop` | Integracion de desarrollo | Si |
| `stg` | Staging / pre-produccion | Si |

### Ramas de Trabajo

| Tipo | Nomenclatura | Ejemplo | Cuando usarla |
|---|---|---|---|
| Feature | `feature/{descripcion}` | `feature/cco-riesgo` | Nueva funcionalidad |
| Fix | `fix/{descripcion}` | `fix/oauth-bancoomeva` | Correccion de bug |
| Hotfix | `hotfix/{descripcion}` | `hotfix/precision-decimal` | Fix urgente en produccion |
| Release | `release/{version}` | `release/1.2.0` | Preparacion de release |
| Chore | `chore/{descripcion}` | `chore/update-dockerfile` | Tareas de mantenimiento |

### Flujo de Trabajo
feature/* ──┐
fix/* ──→ develop ──→ stg ──→ main
hotfix/* ──→ main (directo en emergencias, luego backport a develop)

**Reglas:**
- Nunca hacer push directo a `main` o `develop` — siempre via Pull Request.
- Todo PR debe tener al menos una revision aprobada antes de hacer merge.
- Los hotfixes se aplican directamente a `main` y luego se backportean a `develop`.

---

## Conventional Commits

### Formato
{tipo}({scope}): {descripcion corta}

{cuerpo opcional}

{footer opcional}

### Tipos de Commit

| Tipo | Descripcion | Ejemplo |
|---|---|---|
| `feat` | Nueva funcionalidad | `feat: add CRB clearing system code` |
| `fix` | Correccion de bug | `fix: enforce two-decimal precision for amount` |
| `refactor` | Refactorizacion sin cambio funcional | `refactor: update token generation` |
| `chore` | Tareas de mantenimiento | `chore: update docker-compose config` |
| `docs` | Cambios en documentacion | `docs: update CONTEXT.md` |
| `test` | Agregar o modificar tests | `test: add unit tests for key service` |
| `style` | Cambios de formato sin logica | `style: format code` |
| `perf` | Mejoras de rendimiento | `perf: optimize token cache` |
| `ci` | Cambios en CI/CD | `ci: add sonar analysis to pipeline` |
| `build` | Cambios en sistema de build | `build: update maven dependencies` |

### Ejemplos Reales del Proyecto
feat: add CRB and SRV clearing system codes to ClearingSystemCodeEnum
fix: enforce two-decimal precision for operation amount in Bancoomeva request builder
fix: correct malformed webhook URL by removing redundant protocol prefix
chore: update Credibanco webhook URL to target kv-cco-key-service on port 9097
feat: implement Key management service with DTOs, controllers, and agreement template support
feat: PIN de transacciones, invitaciones y TTL de sesion 24h


---

## Estandares de Codigo Java

1. **Version:** Java 17 obligatorio en todos los servicios.
2. **Framework:** Spring Boot 3.x.
3. **Montos monetarios:** Siempre `BigDecimal` con `RoundingMode.HALF_UP`. Nunca `double` o `float` para valores financieros.
4. **Anotaciones custom:** Usar anotaciones del dominio financiero para expresar semantica del negocio.
5. **Logs:** Nunca incluir datos sensibles (credenciales, llaves, montos de clientes) en texto plano en los logs.
6. **Credenciales:** Nunca hardcodear credenciales en el codigo. Usar siempre variables de entorno.

```java
// Correcto
BigDecimal amount = new BigDecimal("1500000.50");
BigDecimal formatted = amount.setScale(2, RoundingMode.HALF_UP);

// Incorrecto
double amount = 1500000.50; // puede generar errores de precision
```

---

## Estandares de Codigo React / TypeScript

1. **TypeScript strict:** No usar `any`. Usar `unknown` con type narrowing.
2. **Imports:** Siempre usar alias `@/` para imports desde `src/`.
3. **Componentes UI:** Priorizar `@flux/ui`, luego shadcn/ui local.
4. **Mensajes de error:** Siempre en español.
5. **Montos:** Almacenar en centavos internamente (multiplicar/dividir por 100 para display).
6. **Code splitting:** `React.lazy()` en todas las paginas.
7. **ISO 20022:** camelCase en frontend, snake_case en API.

---

## Checklist de Pull Request

Antes de abrir un PR verificar:

- [ ] El codigo compila sin errores (`mvn clean install` o `npm run build`)
- [ ] Los tests pasan (`mvn test` o `npm test`)
- [ ] No hay credenciales hardcodeadas en ningun archivo
- [ ] Los `TODO cambiar en prod` estan resueltos o documentados como pendiente
- [ ] El mensaje de commit sigue Conventional Commits
- [ ] El PR tiene descripcion clara de los cambios
- [ ] Se actualizo el `CONTEXT.md` si el cambio afecta la arquitectura o funcionalidades

### Plantilla de descripcion de PR

```markdown
## Que hace este PR
Descripcion clara de los cambios implementados.

## Como probar
Pasos para verificar que los cambios funcionan correctamente.

## Checklist
- [ ] Tests agregados o actualizados
- [ ] Documentacion actualizada
- [ ] Sin credenciales hardcodeadas
```

---

*[[Home]] | [[Arquitectura]] | [[Despliegue]] | [[Seguridad]] | [[Pendientes]]*