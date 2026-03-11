# Proyecto Fullstack - Bootcamp (Frontend Netlify / Backend Render)
**Contenido:** frontend (HTML/CSS/JS) + backend (Node/Express/Mongoose) + README con plan de clase de 3 horas.

## Estructura
```
project-fullstack/
├─ backend/
│  ├─ package.json
│  ├─ server.js
│  ├─ .env.example
│  ├─ .gitignore
│  ├─ /models
│  │   ├─ User.js
│  │   └─ Activity.js
│  ├─ /routes
│  │   ├─ auth.js
│  │   └─ activities.js
│  └─ /middleware
│      └─ auth.js
└─ frontend/
   ├─ index.html
   ├─ dashboard.html
   ├─ styles.css
   └─ app.js
```

---

## Objetivo de la sesión (3 horas)
Los estudiantes aprenderán a:
- Configurar y ejecutar un backend Node + Express con MongoDB Atlas.
- Implementar autenticación con JWT y consumo de API desde un frontend.
- Crear y consumir endpoints CRUD protegidos.
- Desplegar frontend (Netlify) y backend (Render) y conectar ambos.

### Resultado práctico
Cada estudiante entregará, al final de la clase:
- Un usuario registrado y 3 actividades creadas.
- Demostración (video o en vivo) de la interacción: responder una actividad y que cambie a `completed`.
- Repositorio en GitHub con frontend y backend (monorepo).

---

## Plan de 3 horas (cronograma detallado)

**Duración total: 180 minutos**

1. Preparación y explicación (15 min)
   - Presentación rápida del objetivo y arquitectura (frontend -> backend -> MongoDB Atlas).
   - Mostrar la estructura del repo.

2. Configurar entorno local (25 min)
   - Cada estudiante clona el repo.
   - Backend: `cd backend && npm install`
   - Copiar `.env.example` a `.env` y pegar `MONGODB_URI` y `JWT_SECRET`.
   - Ejecutar `npm run dev` (si no tienen nodemon: `npm start`).
   - Frontend: abrir carpeta `frontend` usando Live Server o `npx serve .` (para evitar CORS por file://).

3. Registro / Login y explicación JWT (20 min)
   - Registrar un usuario desde la interfaz `index.html`.
   - Revisar cómo se guarda el token en `localStorage`.
   - Explicar middleware `auth` y cómo las rutas usan el token.

4. CRUD de actividades (40 min)
   - Crear 3 actividades desde dashboard (ejemplo payload: `{"question":"¿2+2?","answer":"4"}`).
   - Hacer GET /api/activities y mostrar lista.
   - Editar y borrar actividades (usar botones del UI).
   - Mostrar cómo se guarda `interactivePayload` en MongoDB.

5. Interacción (30 min)
   - Realizar la actividad: pulsar "Interactuar", responder la pregunta y comprobar que el backend actualiza `status` a `completed`.
   - Discutir mejoras: validaciones, manejo de respuestas múltiples, y almacenamiento de historial.

6. GitHub + Deploy (30 min)
   - Subir cambios al repo (git add/commit/push).
   - Opcional: paso a paso rápido para conectar a Render (backend) y Netlify (frontend).
   - Mostrar cómo cambiar `API_BASE` en `frontend/app.js` por la URL del backend desplegado.

7. Cierre y entrega (20 min)
   - Cada estudiante comparte su repo o pantalla.
   - Checklist de evaluación (usuario, 3 actividades, interacción funcionando).

---

## Instrucciones rápidas para ejecutar localmente

### Backend
1. Abrir terminal:
```bash
cd backend
npm install
cp .env.example .env
# editar .env y poner MONGODB_URI + JWT_SECRET
npm run dev
```
2. API empezará en `http://localhost:4000` por defecto.

### Frontend
1. Abrir terminal en `/frontend` y ejecutar un servidor estático (por ejemplo):
```bash
npx serve .
```
2. Abrir `http://localhost:5000` (o el puerto que `serve` muestre).
3. Editar `frontend/app.js` y cambiar `API_BASE` a `http://localhost:4000/api`.

---

## Deploy (resumen)
- Subir repo a GitHub (monorepo con frontend/ y backend/).
- Render para backend: crear Web Service apuntando al folder `backend`. Agregar variables de entorno en Render (`MONGODB_URI`, `JWT_SECRET`, `FRONTEND_ORIGIN`).
- Netlify para frontend: conectar repo y apuntar al folder `frontend`. Cambiar `API_BASE` en `app.js` con la URL de Render (o usar variable de entorno de Netlify y reemplazar en build si usas bundler).

---

## Evaluación (rubrica básica)
- Registro/login funcionan: 20 puntos
- CRUD completo (crear, listar, actualizar, eliminar): 30 puntos
- Interacción (resolver actividad y marcar `completed`): 30 puntos
- Repo en GitHub con commit y estructura correcta: 20 puntos

---

## Notas y mejoras sugeridas
- No subir `.env` al repo.
- Añadir endpoint `/api/auth/me` para mostrar datos reales del usuario.
- Mejorar validación y manejo de errores (ej. `express-validator`).
- Para producción: refresh tokens, rate limiting, validaciones en el payload interactivo.
