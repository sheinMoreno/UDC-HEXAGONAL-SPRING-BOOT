# Resumen de Componentes Faltantes

## ✅ COMPLETADO
1. ✅ pom.xml (corregido error de sintaxis)
2. ✅ application.yml y application-dev.yml
3. ✅ Estructura de paquetes completa
4. ✅ Dominio (core/domin):
   - ✅ ValueObject, AggregateRoot, DomainEvent
   - ✅ Contrato y todos sus Value Objects
   - ✅ Empleo y todos sus Value Objects
   - ✅ Usuario y todos sus Value Objects
5. ✅ Puertos (core/port):
   - ✅ ContratoRepository
   - ✅ EmpleoRepository
   - ✅ UsuarioRepository
   - ✅ EmailSenderPort
   - ✅ TokenBlacklistStore
   - ✅ PasswordHasherPort
   - ✅ TokenIssuerPort
   - ✅ PasswordResetTokenStore

## ❌ FALTANTE

### 1. Migración Flyway
- [ ] V1__init.sql en src/main/resources/db/migration/
  - Tabla users
  - Tabla roles (si se necesita)
  - Tabla password_reset_tokens
  - Tabla token_blacklist
  - Tabla contratos
  - Tabla empleos

### 2. Servicios (Casos de Uso) - core/service
- [ ] AuthService (registro, login, logout, forgot/reset password)
- [ ] UsuarioService (CRUD usuarios)
- [ ] ContratoService (CRUD contratos)
- [ ] EmpleoService (CRUD empleos)
- [ ] DTOs de aplicación en core/service/dto
- [ ] Mappers de servicio en core/service/mappers

### 3. Adaptadores JPA - adapter/databases/sql
- [ ] Entidades JPA:
  - [ ] ContratoEntity
  - [ ] EmpleoEntity
  - [ ] UsuarioEntity
- [ ] Repositorios JPA:
  - [ ] ContratoJpaRepository (implementa ContratoRepository)
  - [ ] EmpleoJpaRepository (implementa EmpleoRepository)
  - [ ] UsuarioJpaRepository (implementa UsuarioRepository)
- [ ] Mappers JPA (entidad ↔ dominio):
  - [ ] ContratoEntityMapper
  - [ ] EmpleoEntityMapper
  - [ ] UsuarioEntityMapper

### 4. Adaptadores de Infraestructura
- [ ] Cache (adapter/databases/cache):
  - [ ] Configuración de Caffeine
  - [ ] TokenBlacklistStoreImpl (implementa TokenBlacklistStore)
  - [ ] PasswordResetTokenStoreImpl (implementa PasswordResetTokenStore)
- [ ] JWT (adapter/rest o nuevo paquete):
  - [ ] JwtTokenIssuerAdapter (implementa TokenIssuerPort)
  - [ ] Configuración JWT
- [ ] Email (adapter/rest):
  - [ ] EmailSenderAdapter (implementa EmailSenderPort) - consola/SMTP
- [ ] Password (adapter/rest):
  - [ ] BCryptPasswordHasher (implementa PasswordHasherPort)

### 5. Controllers - entrypoint/rest/v1
- [ ] AuthController:
  - [ ] POST /api/v1/auth/register
  - [ ] POST /api/v1/auth/login
  - [ ] POST /api/v1/auth/logout
  - [ ] POST /api/v1/auth/password/forgot
  - [ ] POST /api/v1/auth/password/reset
- [ ] UsuarioController:
  - [ ] GET /api/v1/users (ADMIN, paginado)
  - [ ] GET /api/v1/users/{id} (ADMIN)
  - [ ] POST /api/v1/users (ADMIN)
  - [ ] PUT /api/v1/users/{id} (ADMIN)
  - [ ] DELETE /api/v1/users/{id} (ADMIN)
  - [ ] GET /api/v1/users/me (autenticado)
- [ ] ContratoController:
  - [ ] GET /api/v1/contratos
  - [ ] GET /api/v1/contratos/{id}
  - [ ] POST /api/v1/contratos
  - [ ] PUT /api/v1/contratos/{id}
  - [ ] DELETE /api/v1/contratos/{id}
- [ ] EmpleoController:
  - [ ] GET /api/v1/empleos
  - [ ] GET /api/v1/empleos/{id}
  - [ ] POST /api/v1/empleos
  - [ ] PUT /api/v1/empleos/{id}
  - [ ] DELETE /api/v1/empleos/{id}
- [ ] DTOs de entrada/salida en entrypoint/rest/v1/dto
- [ ] Mappers de entrada/salida en entrypoint/rest/v1/mappers

### 6. Configuración de Seguridad
- [ ] SecurityConfig:
  - [ ] Configuración JWT
  - [ ] Filtro JWT
  - [ ] Rutas públicas (/api/v1/auth/**, /swagger-ui/**, /api-docs/**)
  - [ ] Rutas protegidas (/api/v1/**)
  - [ ] Configuración de autorización por roles

### 7. Swagger/OpenAPI
- [ ] SwaggerConfig en entrypoint/rest/v1/documentation
- [ ] Configuración bearerAuth
- [ ] Anotaciones @Operation en controllers
- [ ] Ejemplos de requests/responses

### 8. Manejo de Errores
- [ ] GlobalExceptionHandler en entrypoint/rest/error/handler
- [ ] Manejo de:
  - [ ] MethodArgumentNotValidException (validaciones)
  - [ ] AccessDeniedException
  - [ ] AuthenticationException
  - [ ] DomainException/NotFoundException personalizadas
  - [ ] Respuesta homogénea (timestamp, path, message, details)

### 9. Mappers MapStruct
- [ ] Mappers de servicio (core/service/mappers)
- [ ] Mappers de entrada (entrypoint/rest/v1/mappers)
- [ ] Mappers JPA (adapter/databases/sql)

### 10. Configuración Adicional
- [ ] Application properties adicionales si es necesario
- [ ] Configuración de Caffeine Cache
- [ ] Configuración de JPA/Hibernate

### 11. Documentación
- [ ] README.md con:
  - [ ] Instrucciones de ejecución
  - [ ] Configuración de base de datos
  - [ ] Variables de entorno
  - [ ] Seed de usuario admin
  - [ ] Colección Postman

### 12. Postman Collection
- [ ] postman/hexagonal-api.postman_collection.json
- [ ] Variables de colección (accessToken)
- [ ] Scripts para guardar accessToken automáticamente
- [ ] Todas las requests (auth, users, contratos, empleos)

### 13. Clase de Excepciones de Dominio
- [ ] DomainException
- [ ] NotFoundException
- [ ] ValidationException

### 14. Utilidades
- [ ] Clases de configuración JWT
- [ ] Clases de configuración de propiedades

