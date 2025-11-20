# Hexagonal DDD Spring Boot Application

Aplicación Spring Boot implementando Arquitectura Hexagonal y Domain-Driven Design (DDD) con Java 21, Spring Boot 3.2+, PostgreSQL, JWT, Flyway y Swagger.

## 📋 Requisitos

- **Java**: 21+
- **Maven**: 3.8+
- **PostgreSQL**: 13+
- **Spring Boot**: 3.2.0

## 🏗️ Arquitectura

El proyecto sigue los principios de **Arquitectura Hexagonal** y **DDD**:

```
src/main/java/co/edu/udec/smoreno/hexagonal/
├── core/                    # Núcleo del dominio (sin dependencias externas)
│   ├── domin/              # Entidades de dominio, Value Objects, Aggregates
│   ├── port/               # Interfaces (puertos)
│   └── service/            # Casos de uso (servicios de aplicación)
├── adapter/                # Adaptadores (implementaciones)
│   ├── databases/          # Persistencia (JPA, Cache)
│   └── rest/               # Infraestructura (JWT, Email, etc.)
└── entrypoint/             # Puntos de entrada
    └── rest/               # Controllers REST, DTOs, Mappers
```

## 🚀 Configuración e Instalación

### 1. Base de Datos PostgreSQL

Crear la base de datos:

```sql
CREATE DATABASE hexagonal_db;
```

### 2. Variables de Entorno

Configurar las siguientes variables de entorno o modificar `application.yml`:

```bash
# Base de datos
DB_USERNAME=postgres
DB_PASSWORD=postgres

# JWT Secret (usar un secreto fuerte en producción)
JWT_SECRET=change-me-please-use-a-strong-secret-key-in-production-minimum-256-bits
```

### 3. Compilar y Ejecutar

```bash
# Compilar
mvn clean compile

# Ejecutar
mvn spring-boot:run
```

La aplicación estará disponible en: `http://localhost:8080`

## 📚 Endpoints Principales

### Autenticación (Públicos)

- `POST /api/v1/auth/register` - Registro de usuario
- `POST /api/v1/auth/login` - Inicio de sesión (retorna JWT)
- `POST /api/v1/auth/logout` - Cerrar sesión (blacklist token)
- `POST /api/v1/auth/password/forgot` - Solicitar recuperación de contraseña
- `POST /api/v1/auth/password/reset` - Resetear contraseña

### Usuarios (Requiere ADMIN)

- `GET /api/v1/users` - Listar usuarios (paginado)
- `GET /api/v1/users/{id}` - Obtener usuario por ID
- `POST /api/v1/users` - Crear usuario
- `PUT /api/v1/users/{id}` - Actualizar usuario
- `DELETE /api/v1/users/{id}` - Eliminar usuario
- `GET /api/v1/users/me` - Obtener usuario actual (autenticado)

### Contratos (Requiere autenticación)

- `GET /api/v1/contratos` - Listar contratos
- `GET /api/v1/contratos/{id}` - Obtener contrato por ID
- `POST /api/v1/contratos` - Crear contrato
- `PUT /api/v1/contratos/{id}` - Actualizar contrato
- `DELETE /api/v1/contratos/{id}` - Eliminar contrato

### Empleos (Requiere autenticación)

- `GET /api/v1/empleos` - Listar empleos
- `GET /api/v1/empleos/{id}` - Obtener empleo por ID
- `POST /api/v1/empleos` - Crear empleo
- `PUT /api/v1/empleos/{id}` - Actualizar empleo
- `DELETE /api/v1/empleos/{id}` - Eliminar empleo

## 🔐 Autenticación JWT

1. **Registro/Login**: Obtener token JWT
2. **Uso del token**: Incluir en header: `Authorization: Bearer <token>`
3. **Logout**: El token se agrega a blacklist hasta su expiración

### Usuario Admin por Defecto

La migración Flyway crea un usuario admin automáticamente:

- **Username**: `admin`
- **Email**: `admin@example.com`
- **Password**: `Admin123!`
- **Role**: `Admin`

## 📖 Swagger/OpenAPI

Documentación interactiva disponible en:

- **Swagger UI**: http://localhost:8080/swagger-ui.html
- **API Docs**: http://localhost:8080/api-docs

## 🧪 Testing con Postman

Importar la colección de Postman desde: `postman/hexagonal-api.postman_collection.json`

La colección incluye:
- Variables de colección (accessToken)
- Scripts automáticos para guardar el token después de login
- Todas las requests de autenticación, usuarios, contratos y empleos

## 🗄️ Migraciones Flyway

Las migraciones se ejecutan automáticamente al iniciar la aplicación.

- `V1__init.sql`: Crea todas las tablas y usuario admin inicial

## 🔧 Configuración

### application.yml

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/hexagonal_db
    username: ${DB_USERNAME:postgres}
    password: ${DB_PASSWORD:postgres}
  
  jpa:
    hibernate:
      ddl-auto: validate  # Flyway maneja el esquema
  
  flyway:
    enabled: true
    locations: classpath:db/migration

jwt:
  secret: ${JWT_SECRET:change-me-please-use-a-strong-secret-key-in-production-minimum-256-bits}
  accessTokenExpMinutes: 60
  issuer: hexagonal-ddd
  audience: hexagonal-ddd-client
```

## 📦 Estructura de Paquetes

La estructura sigue EXACTAMENTE las especificaciones:

- `core/domin` - Dominio puro (sin dependencias Spring/JPA)
- `core/port` - Interfaces (puertos)
- `core/service` - Casos de uso (servicios de aplicación)
- `adapter/databases/sql` - Repositorios JPA
- `adapter/databases/cache` - Cache (Caffeine)
- `adapter/rest` - Infraestructura (JWT, Email, Password)
- `entrypoint/rest/v1` - Controllers REST
- `entrypoint/rest/error/handler` - Manejo de errores global

## 🛡️ Seguridad

- **JWT**: Tokens con expiración configurable
- **BCrypt**: Hash de contraseñas
- **Blacklist**: Tokens invalidados en cache (Caffeine)
- **Roles**: ADMIN, USER
- **Rutas públicas**: `/api/v1/auth/**`, `/swagger-ui/**`, `/api-docs/**`
- **Rutas protegidas**: `/api/v1/**` (resto)

## 🔍 Validaciones

- Validaciones de dominio en Value Objects
- Validaciones de entrada con Jakarta Validation
- Manejo de errores global con `@ControllerAdvice`

## 📝 Notas

- El dominio (`core/domin`) NO tiene dependencias a Spring/JPA
- Los Value Objects validan invariantes de negocio
- Los servicios orquestan la lógica de aplicación
- Los adaptadores implementan los puertos del dominio
- MapStruct se usa para mapeos entre capas

## 🐛 Solución de Problemas

### Error de conexión a PostgreSQL

Verificar que PostgreSQL esté corriendo y las credenciales sean correctas.

### Error de migración Flyway

Verificar que la base de datos exista y las credenciales tengan permisos para crear tablas.

### Token JWT inválido

Verificar que el secreto JWT sea el mismo en `application.yml` y que el token no haya expirado.

## 📄 Licencia

Este proyecto es de uso educativo.

