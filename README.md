# Portfolio César Ayala - Full Stack

## 📋 Descripción
Portafolio profesional completo de César Ayala desarrollado con arquitectura moderna de backend y frontend separados.

## 🏗️ Arquitectura del Proyecto

```
portfolio-cesar-ayala/
├── backend/                 # API REST con Spring Boot
│   ├── src/main/java/
│   ├── src/main/resources/
│   └── pom.xml
├── frontend/               # Aplicación React con TypeScript
│   ├── src/
│   ├── public/
│   └── package.json
├── docker-compose.yml      # Orquestación de servicios
└── README.md
```

## 🚀 Tecnologías

### Backend
- **Java 17** - Lenguaje principal
- **Spring Boot 3.x** - Framework principal
- **Spring Security** - Autenticación y autorización
- **Spring Data JPA** - Persistencia de datos
- **PostgreSQL** - Base de datos
- **JWT** - Tokens de autenticación
- **Swagger/OpenAPI** - Documentación de API
- **Maven** - Gestión de dependencias

### Frontend
- **React 18** - Framework principal
- **TypeScript** - Tipado estático
- **Vite** - Herramienta de build
- **Tailwind CSS** - Framework de estilos
- **Framer Motion** - Animaciones
- **Zustand** - Gestión de estado
- **Axios** - Cliente HTTP
- **React Router** - Enrutamiento

### DevOps
- **Docker** - Containerización
- **Docker Compose** - Orquestación
- **Nginx** - Servidor web (producción)

## 🛠️ Instalación y Configuración

### Prerrequisitos
- Java 17+
- Node.js 18+
- Docker y Docker Compose
- PostgreSQL 14+ (si no usas Docker)

### Desarrollo Local

#### 1. Backend
```bash
cd backend
./mvnw spring-boot:run
```

#### 2. Frontend
```bash
cd frontend
npm install
npm run dev
```

#### 3. Con Docker
```bash
docker-compose up -d
```

### Variables de Entorno

#### Backend (.env)
```env
DB_USERNAME=cesar
DB_PASSWORD=password123
JWT_SECRET=mySecretKey123456789012345678901234567890
ADMIN_PASSWORD=admin123
```

#### Frontend (.env)
```env
VITE_API_URL=http://localhost:8080/api
VITE_APP_NAME=Portfolio César Ayala
VITE_APP_VERSION=1.0.0
```

## 📚 API Endpoints

### Autenticación
- `POST /api/auth/login` - Iniciar sesión
- `POST /api/auth/register` - Registro
- `POST /api/auth/refresh` - Renovar token

### Proyectos
- `GET /api/projects` - Listar proyectos
- `GET /api/projects/{id}` - Obtener proyecto
- `POST /api/projects` - Crear proyecto
- `PUT /api/projects/{id}` - Actualizar proyecto
- `DELETE /api/projects/{id}` - Eliminar proyecto

### Contacto
- `GET /api/contact` - Información de contacto
- `POST /api/contact/message` - Enviar mensaje

### Documentación
- Swagger UI: `http://localhost:8080/swagger-ui.html`
- OpenAPI JSON: `http://localhost:8080/v3/api-docs`

## 🎨 Características del Frontend

- ⚡ **Vite** para desarrollo ultra rápido
- 🎨 **Tailwind CSS** para estilos modernos
- 🌙 **Modo nocturno** integrado
- 📱 **Responsive design** completo
- 🚀 **Optimización SEO** automática
- ♿ **Accesibilidad** WCAG 2.1
- 🌍 **Internacionalización** (i18n)
- 🎭 **Animaciones fluidas** con Framer Motion

## 🗄️ Base de Datos

### Esquema Principal
- **users** - Usuarios del sistema
- **projects** - Proyectos del portafolio
- **technologies** - Tecnologías utilizadas
- **messages** - Mensajes de contacto
- **experiences** - Experiencia laboral
- **education** - Formación académica

## 🧪 Testing

### Backend
```bash
cd backend
./mvnw test
```

### Frontend
```bash
cd frontend
npm run test
```

## 🚀 Despliegue

### Desarrollo
```bash
docker-compose up -d
```

### Producción
```bash
docker-compose --profile production up -d
```

## 📝 Scripts Útiles

### Backend
```bash
./mvnw clean compile    # Limpiar y compilar
./mvnw spring-boot:run  # Ejecutar aplicación
./mvnw test            # Ejecutar tests
./mvnw package         # Crear JAR
```

### Frontend
```bash
npm run dev           # Servidor de desarrollo
npm run build         # Build para producción
npm run preview       # Preview del build
npm run test          # Ejecutar tests
npm run lint          # Linter
```

## 👨‍💻 Autor

**César Ayala**
- 📧 Email: cesarjam02@gmail.com
- 💼 LinkedIn: [César Ayala](https://www.linkedin.com/in/césar-javier-ayala-martínez-8002b4178/)
- 🐙 GitHub: [cesarjam02](https://github.com/cesarjam02)

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 🤝 Contribuciones

Las contribuciones son bienvenidas. Por favor, abre un issue o pull request.

---

**Desarrollado con ❤️ por César Ayala**