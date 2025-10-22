# herencias.ai

Plataforma web para despachos y asesorías que necesitan gestionar trámites de herencias con rapidez, seguridad y trazabilidad. El proyecto está organizado como un monorepo con un backend en Node.js/Express y un frontend en React (Vite).

## Estructura del proyecto

```
├── backend          # API REST + WebSockets (Node.js, Express, Socket.IO, MongoDB)
├── frontend         # SPA con React + Vite
├── README.md
└── .gitignore
```

### Backend

* Express con middlewares de seguridad (`helmet`, `cors`, `express-rate-limit`, `csurf`).
* Autenticación con JWT almacenado en cookie HTTP-only, protección CSRF opcional.
* MongoDB/Mongoose para usuarios, clientes, expedientes y documentos.
* Socket.IO para notificaciones en tiempo real de cambios en los expedientes y documentos.
* Servicios reutilizables para cálculos fiscales y metadatos de documentos.
* Tests unitarios ejecutados con el `node:test` runner incorporado en Node.js (`backend/src/tests`).

### Frontend

* React 18 con Vite y TypeScript.
* Ruteo con `react-router-dom`, contexto de autenticación y consumo de la API mediante Axios.
* Conexión a WebSockets con `socket.io-client` para refrescar expedientes en vivo.
* Utilidades comprobables con el runner `node:test` sin dependencias externas adicionales.
* Estilos básicos responsivos incluidos en `src/index.css` (se pueden sustituir por un sistema de diseño completo en el futuro).

## Requisitos previos

* Node.js >= 18
* npm >= 9
* Instancia de MongoDB accesible (puedes usar `docker run -p 27017:27017 mongo` durante el desarrollo).

## Variables de entorno

Copia los archivos `.env.example` de cada paquete y ajusta los valores:

```
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Parámetros principales:

* `DATABASE_URL`: cadena de conexión a MongoDB.
* `CLIENT_URL`: URL del frontend permitida en CORS y cookies.
* `VITE_API_URL`: URL base para las peticiones HTTP del frontend.
* `VITE_SOCKET_URL`: URL del servidor de WebSockets.

## Scripts principales

### Backend

```
cd backend
npm install
npm run dev      # Inicia la API con recarga automática (nodemon)
npm test         # Ejecuta los tests con node --test
```

### Frontend

```
cd frontend
npm install
npm run dev      # Inicia Vite en modo desarrollo
npm run build    # Construye la versión de producción
npm test         # Ejecuta los tests con node --test
```

Con ambos servicios en marcha (`frontend` y `backend`), la aplicación estará disponible en `http://localhost:5173` y se comunicará con la API (`http://localhost:4000`).

## Próximos pasos sugeridos

* Configurar almacenamiento de documentos (p.ej. S3, Google Cloud Storage) en lugar de metadatos en memoria.
* Añadir analíticas y reportes avanzados para la evolución de los expedientes.
* Integrar pasarelas de pago y firma digital para completar el flujo de trabajo.
* Ampliar la batería de tests (end-to-end, integración) y la observabilidad (logging estructurado, métricas, tracing).
