# Frontend - César Ayala Portfolio

## Descripción
Aplicación frontend moderna para el portafolio personal de César Ayala. Desarrollada con tecnologías modernas para una experiencia de usuario excepcional.

## Tecnologías
- **Framework**: React 18 + TypeScript
- **Build Tool**: Vite
- **Styling**: Tailwind CSS + CSS Modules
- **State Management**: Zustand
- **HTTP Client**: Axios
- **Icons**: Lucide React
- **Animations**: Framer Motion
- **Testing**: Vitest + Testing Library

## Estructura del Proyecto
```
frontend/
├── public/
│   ├── favicon.ico
│   └── assets/
├── src/
│   ├── components/      # Componentes reutilizables
│   │   ├── ui/         # Componentes base
│   │   ├── layout/     # Componentes de layout
│   │   └── sections/   # Secciones específicas
│   ├── pages/          # Páginas principales
│   ├── hooks/          # Custom hooks
│   ├── services/       # Servicios API
│   ├── store/          # Estado global
│   ├── types/          # Tipos TypeScript
│   ├── utils/          # Utilidades
│   ├── styles/         # Estilos globales
│   └── App.tsx
├── package.json
└── vite.config.ts
```

## Instalación y Ejecución

### Prerrequisitos
- Node.js 18+
- npm o yarn

### Configuración
1. Instalar dependencias: `npm install`
2. Configurar variables de entorno en `.env`
3. Ejecutar en desarrollo: `npm run dev`
4. Build para producción: `npm run build`

### Scripts Disponibles
- `npm run dev` - Servidor de desarrollo
- `npm run build` - Build para producción
- `npm run preview` - Preview del build
- `npm run test` - Ejecutar tests
- `npm run lint` - Linter

## Características
- ⚡ **Vite** para desarrollo ultra rápido
- 🎨 **Tailwind CSS** para estilos modernos
- 🌙 **Modo nocturno** integrado
- 📱 **Responsive design** completo
- 🚀 **Optimización SEO** automática
- ♿ **Accesibilidad** WCAG 2.1
- 🌍 **Internacionalización** (i18n)

## Variables de Entorno
```env
VITE_API_URL=http://localhost:8080/api
VITE_APP_NAME=Portfolio César Ayala
VITE_APP_VERSION=1.0.0
```

