# Seguridad

> Hallazgos de seguridad detectados, pendientes criticos y recomendaciones para el ecosistema.

---

## Credenciales Hardcodeadas Detectadas

Durante la revision de repositorios se encontraron las siguientes credenciales en texto plano
que deben ser rotadas y movidas a variables de entorno de forma urgente:

| Repositorio | Archivo | Tipo | Estado |
|---|---|---|---|
| ach-integration-service | `docker-compose.yml` | Contrasena de base de datos RDS | ⚠️ Pendiente rotar |
| gt-colombia-kv-cco | Configuracion | Llave AES maestra | ⚠️ Pendiente verificar |
| gt-colombia-cco | Configuracion | Credenciales Credibanco | ⚠️ Pendiente verificar |

> **Accion requerida:** Rotar todas las credenciales expuestas, moverlas a variables de
> entorno o un gestor de secretos, y verificar que no hayan sido comprometidas.

---

## TODO en Produccion Pendientes

Los siguientes commits tienen configuraciones marcadas como pendientes de cambiar
antes del despliegue a produccion:

| Repositorio | Commit | Descripcion | Prioridad |
|---|---|---|---|
| gt-colombia-kv-cco | `c72fce2` | TODO cambiar en prod | 🔴 Urgente |
| gt-colombia-backend-gt-colombia-cco | `c726d9a` | TODO cambiar en prod | 🔴 Urgente |

> **Accion requerida:** Revisar y resolver estos TODOs antes de cualquier despliegue
> a produccion. Escalar al arquitecto si no esta claro que debe cambiarse.

---

## Recomendaciones Generales

### Credenciales y Secretos

- Nunca commitear credenciales reales en ningun archivo del repositorio.
- Usar siempre `.env` local (ignorado por `.gitignore`) para credenciales de desarrollo.
- Para produccion usar un gestor de secretos (AWS Secrets Manager, Vault, etc.).
- Rotar las llaves AES periodicamente segun la politica de seguridad del equipo.
- Verificar periodicamente con `git log --all -S "password"` que no haya credenciales en el historial.

### Autenticacion

- Todos los endpoints de la API deben estar protegidos con autenticacion.
- Usar TTL de sesion de 24 horas maximo para tokens de acceso.
- Implementar 2FA para usuarios con acceso a funcionalidades financieras criticas.
- Validar PIN antes de ejecutar cualquier transaccion de fondos.

### Datos Sensibles en Logs

- Nunca loguear credenciales, tokens, llaves criptograficas ni montos de clientes.
- Usar masking en logs para campos sensibles (`****` para passwords, ultimos 4 digitos para cuentas).
- Revisar los logs de diagnostico agregados en Credibanco (commit `4b94822`) para
  asegurarse de que no exponen informacion sensible en produccion.

### Docker y Contenedores

- Nunca usar `latest` como tag de imagen en produccion — siempre usar versiones especificas.
- Revisar que los archivos `.env` con credenciales reales no sean copiados dentro de las imagenes Docker.
- Usar `Dockerfile.runtime` (solo JRE) en lugar de `Dockerfile` completo para reducir la superficie de ataque.

### Base de Datos

- Usar usuarios de base de datos con permisos minimos por servicio.
- No usar el usuario `admin` o `root` en produccion.
- Habilitar SSL en conexiones a RDS en produccion.

---

## Auditoria de Seguridad Pendiente

| Area | Estado | Prioridad |
|---|---|---|
| Rotar credencial hardcodeada en ach-integration-service | Pendiente | 🔴 Urgente |
| Resolver TODO en prod en kv-cco y gt-colombia-cco | Pendiente | 🔴 Urgente |
| Revisar logs de diagnostico Credibanco en produccion | Pendiente | 🟡 Alta |
| Configurar rotacion automatica de llaves AES | Pendiente | 🟡 Alta |
| Implementar rate limiting en APIs publicas | Pendiente | 🟡 Alta |
| Revisar permisos de usuarios de base de datos | Pendiente | 🟡 Alta |
| Configurar SSL en conexiones RDS produccion | Pendiente | 🟠 Media |
| Agregar headers de seguridad HTTP (CORS, CSP, HSTS) | Pendiente | 🟠 Media |

---

## Como Reportar un Hallazgo de Seguridad

Si encuentras una credencial expuesta, una vulnerabilidad o un TODO critico:

1. **No lo resuelvas solo** — escala al arquitecto inmediatamente.
2. **No commitees** la solucion directamente a `main`.
3. **Documenta** el hallazgo en este documento con repositorio, archivo y descripcion.
4. **Crea un issue privado** en GitHub con el detalle del hallazgo.
5. **Rota la credencial** antes de hacer cualquier despliegue a produccion.

---

*[[Home]] | [[Arquitectura]] | [[Convenciones]] | [[Despliegue]] | [[Pendientes]]*