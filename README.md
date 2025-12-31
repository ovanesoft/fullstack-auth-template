# 🔐 Fullstack Auth Template

Template completo de autenticación listo para producción.

![Node.js](https://img.shields.io/badge/Node.js-18+-green)
![React](https://img.shields.io/badge/React-18+-blue)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)

## ✨ Características

### Autenticación
- ✅ Login/Registro con email y contraseña
- ✅ OAuth con **Google**
- ✅ OAuth con **Facebook**
- ✅ Verificación de email
- ✅ Recuperación de contraseña
- ✅ JWT con refresh tokens
- ✅ Sesiones seguras

### Seguridad
- ✅ Rate limiting (general, login, registro, password reset)
- ✅ Protección XSS
- ✅ Protección SQL Injection
- ✅ Protección CSRF
- ✅ Headers de seguridad (Helmet)
- ✅ Sanitización de inputs
- ✅ Bloqueo de cuenta por intentos fallidos

### Arquitectura
- ✅ Sistema **multi-tenant**
- ✅ Roles y permisos (root, admin, manager, user)
- ✅ Sistema de invitaciones por email
- ✅ Auditoría de acciones

### Stack
- **Backend:** Node.js, Express, PostgreSQL
- **Frontend:** React, Vite, Tailwind CSS
- **Email:** Resend
- **Deploy:** Render (con Blueprint)

---

## 🚀 Quick Start

### 1. Clonar el template

```bash
# Si es template de GitHub
gh repo create mi-proyecto --template ovanesoft/fullstack-auth-template

# O clonar directamente
git clone https://github.com/ovanesoft/fullstack-auth-template.git mi-proyecto
cd mi-proyecto
```

### 2. Instalar dependencias

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 3. Configurar base de datos

```bash
# Crear base de datos PostgreSQL
createdb mi_proyecto

# Ejecutar schema
psql -d mi_proyecto -f backend/src/database/schema.sql
```

### 4. Configurar variables de entorno

```bash
# Backend
cd backend
cp .env.example .env
# Editar .env con tus valores
```

### 5. Iniciar desarrollo

```bash
# Terminal 1 - Backend
cd backend
npm run dev

# Terminal 2 - Frontend
cd frontend
npm run dev
```

---

## 📋 Variables de Entorno

### Backend (.env)

```env
# App
NODE_ENV=development
PORT=3000

# Database
DATABASE_URL=postgresql://usuario:password@localhost:5432/mi_proyecto

# JWT (generar con: openssl rand -hex 32)
JWT_SECRET=tu_jwt_secret_aqui
JWT_REFRESH_SECRET=tu_refresh_secret_aqui
SESSION_SECRET=tu_session_secret_aqui
JWT_EXPIRES_IN=7d
JWT_REFRESH_EXPIRES_IN=30d

# Google OAuth
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_CALLBACK_URL=http://localhost:3000/api/auth/google/callback

# Facebook OAuth
FACEBOOK_APP_ID=
FACEBOOK_APP_SECRET=
FACEBOOK_CALLBACK_URL=http://localhost:3000/api/auth/facebook/callback

# Email (Resend)
RESEND_API_KEY=
EMAIL_FROM=MiApp <noreply@midominio.com>

# Frontend URL
FRONTEND_URL=http://localhost:5173
```

### Frontend (.env)

```env
VITE_API_URL=http://localhost:3000
```

---

## 🔧 Configuración de OAuth

### Google

1. Ir a [Google Cloud Console](https://console.cloud.google.com)
2. Crear proyecto nuevo
3. APIs & Services → Credentials → Create OAuth Client ID
4. Application type: Web application
5. Authorized redirect URIs: `http://localhost:3000/api/auth/google/callback`
6. Copiar Client ID y Client Secret

### Facebook

1. Ir a [Facebook Developers](https://developers.facebook.com)
2. Crear nueva app (tipo: Consumer)
3. Agregar producto: Facebook Login
4. Settings → Valid OAuth Redirect URIs: `http://localhost:3000/api/auth/facebook/callback`
5. Settings → Basic: copiar App ID y App Secret

---

## 🚢 Deploy en Render

1. Fork o usa este template en tu GitHub
2. Ir a [Render](https://render.com)
3. New → Blueprint
4. Conectar tu repositorio
5. Render detectará `render.yaml` automáticamente
6. Configurar variables de entorno
7. Deploy!

### Configuración de dominio personalizado

```
# DNS Records
A     @     216.24.57.1
CNAME www   tu-frontend.onrender.com
CNAME api   tu-backend.onrender.com
```

---

## 📁 Estructura del Proyecto

```
├── backend/
│   ├── src/
│   │   ├── config/         # Database, Passport
│   │   ├── controllers/    # Business logic
│   │   ├── database/       # SQL schema
│   │   ├── middleware/     # Auth, Security
│   │   ├── routes/         # API endpoints
│   │   └── utils/          # Email, helpers
│   └── package.json
├── frontend/
│   ├── public/             # Static assets
│   ├── src/
│   │   ├── api/            # Axios config
│   │   ├── context/        # Auth context
│   │   └── pages/          # React components
│   └── package.json
├── render.yaml             # Render Blueprint
└── TEMPLATE_SETUP.md       # Customization guide
```

---

## 🎨 Personalización

Ver [TEMPLATE_SETUP.md](./TEMPLATE_SETUP.md) para guía completa de personalización:
- Cambiar logo y branding
- Configurar OAuth
- Configurar emails
- Deploy a producción

---

## 📄 Páginas Incluidas

| Ruta | Descripción |
|------|-------------|
| `/login` | Inicio de sesión |
| `/register` | Registro de usuario |
| `/forgot-password` | Recuperar contraseña |
| `/reset-password` | Restablecer contraseña |
| `/verify-email` | Verificación de email |
| `/dashboard` | Panel principal (protegido) |
| `/privacy` | Política de privacidad |
| `/terms` | Términos de servicio |
| `/data-deletion` | Instrucciones eliminación de datos |

---

## 🔒 Seguridad Implementada

| Protección | Implementación |
|------------|----------------|
| XSS | Sanitización de inputs + CSP headers |
| SQL Injection | Queries parametrizadas |
| CSRF | SameSite cookies + CORS |
| Brute Force | Rate limiting + account lockout |
| Password | Bcrypt hashing + validación fuerte |
| Sessions | JWT + Refresh tokens + HttpOnly cookies |

---

## 📝 API Endpoints

### Auth
```
POST /api/auth/register     - Registro
POST /api/auth/login        - Login
POST /api/auth/logout       - Logout
POST /api/auth/refresh      - Refresh token
GET  /api/auth/me           - Usuario actual
GET  /api/auth/verify-email - Verificar email
POST /api/auth/forgot-password - Solicitar reset
POST /api/auth/reset-password  - Resetear password

GET  /api/auth/google          - OAuth Google
GET  /api/auth/google/callback
GET  /api/auth/facebook        - OAuth Facebook
GET  /api/auth/facebook/callback
```

### Users
```
GET    /api/users           - Listar usuarios
GET    /api/users/:id       - Obtener usuario
PATCH  /api/users/:id       - Actualizar usuario
DELETE /api/users/:id       - Eliminar usuario
```

### Tenants
```
GET    /api/tenants         - Listar tenants
POST   /api/tenants         - Crear tenant
GET    /api/tenants/:id     - Obtener tenant
PATCH  /api/tenants/:id     - Actualizar tenant
```

### Invitations
```
GET  /api/invitations       - Listar invitaciones
POST /api/invitations       - Crear invitación
POST /api/invitations/accept - Aceptar invitación
```

---

## 🤝 Contribuir

1. Fork el proyecto
2. Crear branch (`git checkout -b feature/nueva-feature`)
3. Commit (`git commit -m 'Add nueva feature'`)
4. Push (`git push origin feature/nueva-feature`)
5. Abrir Pull Request

---

## 📄 Licencia

MIT License - usa este template libremente para tus proyectos.

---

Hecho con ❤️ para ahorrar horas de configuración en cada nuevo proyecto.
