# Guia de Despliegue

> Instrucciones para levantar el ecosistema completo en cualquier ambiente.

---

## Orden de Arranque

El orden es critico. Si un servicio arranca antes que sus dependencias, falla al iniciar.
Paso 1 → gt-config-server (puerto 8888)
Paso 2 → gt-eureka-server (puerto 8761)
Paso 3 → kv-cco-key-service (puerto 9097)
Paso 4 → kv-core-key-service (puerto 8080)
Paso 5 → ach-integration-service
Paso 6 → gt-colombia-cco
Paso 7 → gt-colombia-indirectos
Paso 8 → spi-web / spi-base-front-end


---

## Variables de Entorno por Servicio

### Variables Comunes (todos los microservicios Java)

```env
SPRING_PROFILES_ACTIVE=dev|staging|prod
SPRING_APPLICATION_NAME=nombre-del-servicio
SPRING_CLOUD_CONFIG_URI=http://gt-config-server:8888
EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/
```

### ACH Integration Service

```env
PORT=8080
SPRING_PROFILES_ACTIVE=dev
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

### KV CCO

```env
SERVER_PORT=9097
SPRING_PROFILES_ACTIVE=dev
DB_URL=jdbc:postgresql://localhost:5432/kv_cco_db
DB_USERNAME=
DB_PASSWORD=
AES_MASTER_KEY=
```

### KV Core

```env
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=dev
DB_URL=jdbc:postgresql://localhost:5432/kv_core_db
DB_USERNAME=
DB_PASSWORD=
EUREKA_CLIENT_SERVICEURL_DEFAULTZONE=http://eureka-server:8761/eureka/
SPRING_CLOUD_CONFIG_URI=http://gt-config-server:8888
```

### GT Colombia CCO (Credibanco)

```env
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=dev
CREDIBANCO_CLIENT_ID=
CREDIBANCO_CLIENT_SECRET=
CREDIBANCO_API_URL=
CREDIBANCO_WEBHOOK_URL=http://kv-cco-key-service:9097/webhook
```

### GT Colombia Indirectos

```env
SERVER_PORT=8080
SPRING_PROFILES_ACTIVE=dev
BANCOLOMBIA_CLIENT_ID=
BANCOLOMBIA_CLIENT_SECRET=
BANCOLOMBIA_API_URL=
BANCOOMEVA_CLIENT_ID=
BANCOOMEVA_CLIENT_SECRET=
BANCOOMEVA_API_URL=
```

### Flux Core Backend

```env
APP_URL=http://localhost:8000
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=flux_db
DB_USERNAME=postgres
DB_PASSWORD=
PASSPORT_PRIVATE_KEY=
PASSPORT_PUBLIC_KEY=
```

### Flux Conciliation Backend

```env
APP_URL=http://localhost:8000
DB_CONNECTION=pgsql
DB_HOST=127.0.0.1
DB_PORT=5432
DB_DATABASE=flux-db-conciliation
DB_USERNAME=postgres
DB_PASSWORD=
```

---

## Comandos Docker por Servicio

### Levantar un servicio individual

```bash
# Navegar a la carpeta del servicio
cd nombre-del-servicio

# Configurar variables de entorno
cp .env.example .env
# Editar .env con los valores correctos

# Build y arranque
docker-compose up --build

# En segundo plano
docker-compose up -d --build

# Ver logs
docker-compose logs -f

# Detener
docker-compose down
```

### Verificar red Docker del ecosistema

```bash
# Verificar que la red core existe
docker network ls | grep gt-colombia-backend-gt-colombia-core_default

# Si no existe, levantar primero el core
cd gt-colombia-backend-gt-colombia-core
docker-compose up -d
```

### Levantar SonarQube para analisis de calidad

```bash
docker-compose -f docker-compose-sonar.yml up -d

# Ejecutar analisis (desde el repo del servicio)
mvn sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.token=TU_TOKEN
```

---

## Compilacion Java (Maven)

```bash
# Compilar todos los modulos
mvn clean install

# Compilar sin tests
mvn clean install -DskipTests

# Compilar modulo especifico
mvn clean install -pl nombre-modulo

# Ejecutar localmente
mvn spring-boot:run

# Ejecutar tests
mvn test
```

## Compilacion Frontend (React / Angular)

```bash
# Instalar dependencias
npm install
# o con pnpm (flux-core-frontend)
pnpm install

# Ejecutar en desarrollo
npm run dev
# o
ng serve

# Build para produccion
npm run build
# o
ng build --configuration production
```

---

## Perfiles de Spring Boot

| Perfil | Descripcion | Cuando usar |
|---|---|---|
| `dev` | Desarrollo local, H2 o BD local | Desarrollo diario |
| `staging` | Ambiente de pruebas con servicios reales | QA y pruebas de integracion |
| `prod` | Produccion con RDS y APIs productivas | Deploy oficial |

---

## Health Checks

```bash
# Verificar estado de cualquier servicio Spring Boot
curl http://localhost:PUERTO/actuator/health

# Verificar Config Server
curl http://localhost:8888/actuator/health

# Verificar Eureka
curl http://localhost:8761/actuator/health

# Ver configuracion cargada para un servicio
curl http://localhost:8888/nombre-servicio/dev/main
```

---

*[[Home]] | [[Arquitectura]] | [[Convenciones]] | [[Seguridad]] | [[Pendientes]]*
