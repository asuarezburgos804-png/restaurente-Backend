# Implementación del Backend con Spring

## 1. Estructura del Proyecto

### 1.1 Capas de la Aplicación

```
src/main/java/com/restaurant/restaurant_api/
├── config/         # Configuraciones de Spring
├── controllers/    # Controladores REST
├── dto/           # Objetos de Transferencia de Datos
├── models/        # Entidades JPA
├── repositories/  # Repositorios JPA
├── services/      # Lógica de negocio
└── exceptions/    # Manejo de excepciones
```

## 2. Tecnologías Principales

### 2.1 Spring Boot (3.2.2)

- Configuración automática
- Servidor Tomcat embebido
- Gestión de dependencias
- DevTools para desarrollo

### 2.2 Spring Security

- Autenticación basada en JWT
- Control de acceso basado en roles
- Filtros de seguridad personalizados
- Protección contra CSRF y XSS

### 2.3 Spring Data JPA

- Repositorios JPA
- Mapeo objeto-relacional
- Transacciones automáticas
- Consultas derivadas y personalizadas

### 2.4 MySQL

- Base de datos relacional
- Esquema optimizado
- Índices y relaciones
- Scripts de inicialización

## 3. Implementación por Componentes

### 3.1 Configuración (config/)

#### SecurityConfig

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity
public class SecurityConfig {
    // Configuración de seguridad
    // Definición de filtros
    // Reglas de autorización
    // Configuración de CORS
}
```

#### JwtConfig

```java
@Configuration
public class JwtConfig {
    // Configuración de JWT
    // Secretos y tiempos de expiración
    // Generación y validación de tokens
}
```

### 3.2 Controladores (controllers/)

#### Estructura Común

```java
@RestController
@RequestMapping("/api/resource")
public class ResourceController {
    @Autowired
    private ResourceService service;

    @GetMapping
    public List<ResourceDTO> getAll() { ... }

    @GetMapping("/{id}")
    public ResourceDTO getById(@PathVariable Long id) { ... }

    @PostMapping
    public ResourceDTO create(@Valid @RequestBody CreateRequest request) { ... }

    @PutMapping("/{id}")
    public ResourceDTO update(@PathVariable Long id, @Valid @RequestBody UpdateRequest request) { ... }

    @DeleteMapping("/{id}")
    public void delete(@PathVariable Long id) { ... }
}
```

### 3.3 Servicios (services/)

#### Estructura Común

```java
@Service
@Transactional
public class ResourceService {
    @Autowired
    private ResourceRepository repository;

    public List<ResourceDTO> findAll() { ... }

    public ResourceDTO findById(Long id) { ... }

    public ResourceDTO create(CreateRequest request) { ... }

    public ResourceDTO update(Long id, UpdateRequest request) { ... }

    public void delete(Long id) { ... }
}
```

### 3.4 Repositorios (repositories/)

#### Estructura Común

```java
@Repository
public interface ResourceRepository extends JpaRepository<Resource, Long> {
    // Consultas personalizadas
    Optional<Resource> findByName(String name);
    List<Resource> findByCategory(Category category);

    // Consultas con JPQL
    @Query("SELECT r FROM Resource r WHERE ...")
    List<Resource> findCustom(...);
}
```

### 3.5 DTOs (dto/)

#### Estructura

```java
public class ResourceDTO {
    // Campos para transferencia de datos
    private Long id;
    private String name;
    // Getters y setters
}

public class CreateRequest {
    // Campos para creación
    @NotNull
    private String name;
    // Validaciones y getters/setters
}

public class UpdateRequest {
    // Campos para actualización
    private String name;
    // Validaciones y getters/setters
}
```

## 4. Características Implementadas

### 4.1 Seguridad

- Autenticación JWT
- Roles y permisos
- Protección de endpoints
- Manejo de sesiones

### 4.2 Validación

- Validación de entrada
- Manejo de errores
- Respuestas consistentes
- Mensajes personalizados

### 4.3 Transacciones

- Gestión automática
- Rollback en errores
- Consistencia de datos
- Operaciones atómicas

### 4.4 Auditoría

- Timestamps automáticos
- Registro de cambios
- Trazabilidad
- Logging

## 5. Patrones de Diseño Utilizados

### 5.1 DTO (Data Transfer Object)

- Separación de modelos y DTOs
- Mapeo entre entidades y DTOs
- Validación en capa de DTO
- Versionado de API

### 5.2 Repository

- Abstracción de datos
- Consultas reutilizables
- Separación de responsabilidades
- Pruebas unitarias simplificadas

### 5.3 Service Layer

- Lógica de negocio centralizada
- Transacciones
- Validaciones complejas
- Composición de operaciones

### 5.4 Builder

- Construcción de objetos complejos
- Inmutabilidad
- Validación en construcción
- Legibilidad del código

## 6. Buenas Prácticas Implementadas

### 6.1 Código

- Clean Code
- SOLID Principles
- DRY (Don't Repeat Yourself)
- Comentarios significativos

### 6.2 API REST

- Versionado
- Documentación
- Paginación
- HATEOAS

### 6.3 Seguridad

- Sanitización de entrada
- Validación de datos
- Encriptación
- Manejo de secretos

### 6.4 Base de Datos

- Índices optimizados
- Relaciones apropiadas
- Normalización
- Manejo de transacciones

## 7. Manejo de Errores

### 7.1 GlobalExceptionHandler

```java
@RestControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(ResourceNotFoundException.class)
    public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
        // Manejo de error 404
    }

    @ExceptionHandler(ValidationException.class)
    public ResponseEntity<ErrorResponse> handleValidation(ValidationException ex) {
        // Manejo de error 400
    }

    @ExceptionHandler(Exception.class)
    public ResponseEntity<ErrorResponse> handleGeneral(Exception ex) {
        // Manejo de error 500
    }
}
```

### 7.2 Excepciones Personalizadas

```java
public class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}

public class ValidationException extends RuntimeException {
    private List<String> errors;

    public ValidationException(String message, List<String> errors) {
        super(message);
        this.errors = errors;
    }
}
```

## 8. Pruebas

### 8.1 Pruebas Unitarias

```java
@SpringBootTest
class ResourceServiceTest {
    @MockBean
    private ResourceRepository repository;

    @Autowired
    private ResourceService service;

    @Test
    void whenCreateResource_thenSuccess() {
        // Configuración
        // Ejecución
        // Verificación
    }
}
```

### 8.2 Pruebas de Integración

```java
@SpringBootTest
@AutoConfigureMockMvc
class ResourceControllerTest {
    @Autowired
    private MockMvc mockMvc;

    @Test
    void whenGetResource_thenSuccess() throws Exception {
        mockMvc.perform(get("/api/resources/1"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$.id").value(1));
    }
}
```

## 9. Despliegue

### 9.1 Perfiles

- development
- staging
- production

### 9.2 Configuración

```properties
# application-prod.properties
spring.datasource.url=jdbc:mysql://prod-db:3306/restaurant_db
spring.jpa.hibernate.ddl-auto=validate
logging.level.root=WARN
```

### 9.3 Empaquetado

```bash
./mvnw clean package -P prod
```

### 9.4 Ejecución

```bash
java -jar target/restaurant-api.war --spring.profiles.active=prod
```
