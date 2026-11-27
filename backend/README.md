# Backend - César Ayala Portfolio API

## Descripción
API REST para el portafolio personal de César Ayala. Desarrollada con tecnologías modernas para gestión de proyectos, contactos y contenido dinámico.

## Tecnologías
- **Framework**: Spring Boot 3.x
- **Lenguaje**: Java 17+
- **Base de Datos**: PostgreSQL
- **ORM**: Hibernate/JPA
- **Seguridad**: Spring Security + JWT
- **Documentación**: Swagger/OpenAPI 3
- **Testing**: JUnit 5 + Mockito

## Estructura del Proyecto
```
backend/
├── src/main/java/com/cesarayala/portfolio/
│   ├── PortfolioApplication.java
│   ├── config/          # Configuraciones
│   ├── controller/      # Controladores REST
│   ├── service/         # Lógica de negocio
│   ├── repository/      # Acceso a datos
│   ├── entity/          # Entidades JPA
│   ├── dto/             # Data Transfer Objects
│   ├── security/        # Configuración de seguridad
│   └── exception/       # Manejo de excepciones
├── src/main/resources/
│   ├── application.yml
│   └── data.sql
└── src/test/           # Tests
```

## Instalación y Ejecución

### Prerrequisitos
- Java 17+
- PostgreSQL 14+
- Maven 3.8+

### Configuración
1. Clonar el repositorio
2. Configurar base de datos en `application.yml`
3. Ejecutar: `mvn spring-boot:run`

### Endpoints Principales
- `GET /api/projects` - Listar proyectos
- `POST /api/projects` - Crear proyecto
- `GET /api/contact` - Información de contacto
- `POST /api/contact/message` - Enviar mensaje

## Documentación API
Una vez ejecutado el proyecto, la documentación estará disponible en:
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

