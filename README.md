# 🚀 Simulador Backend API

Backend API para el simulador. Recopila datos de visitantes (IP, geolocalización, User-Agent, etc.) y envía notificaciones a Discord mediante webhooks.

---

## 📁 Estructura del Proyecto

```
backend/
├── src/
│   ├── config/
│   │   └── index.js          # Configuración centralizada de variables de entorno
│   ├── controllers/
│   │   └── trackingController.js  # Lógica de negocio del tracking
│   ├── middlewares/
│   │   ├── corsMiddleware.js  # Configuración de CORS
│   │   ├── errorHandler.js    # Manejo global de errores
│   │   └── rateLimiter.js     # Rate limiting
│   ├── routes/
│   │   └── trackingRoutes.js  # Definición de rutas y validaciones
│   ├── services/
│   │   ├── discordService.js  # Envío de webhooks a Discord
│   │   └── geolocationService.js  # API de geolocalización por IP
│   ├── utils/
│   │   ├── dateFormatter.js   # Formateo de fechas
│   │   └── ipExtractor.js     # Extracción de IP real
│   └── server.js              # Punto de entrada del servidor
├── .env.example               # Plantilla de variables de entorno
├── .gitignore
├── package.json
└── README.md
```

---

## ⚙️ Variables de Entorno

| Variable | Descripción | Requerida | Valor por defecto |
|----------|-------------|-----------|-------------------|
| `PORT` | Puerto del servidor | No | `3000` |
| `DISCORD_WEBHOOK_URL` | URL del webhook de Discord | **Sí** | - |
| `ALLOWED_ORIGINS` | Dominios CORS separados por comas | **Sí** | `*` |
| `GEOLOCATION_API_KEY` | API key del proveedor de geolocalización | No | - |
| `GEOLOCATION_PROVIDER` | Proveedor: `ip-api` o `ipinfo` | No | `ip-api` |
| `RATE_LIMIT_MAX` | Máximo de peticiones por ventana | No | `10` |
| `RATE_LIMIT_WINDOW_MINUTES` | Ventana de tiempo (minutos) | No | `15` |

---

## 🚀 Instalación

### 1. Clonar y configurar

```bash
cd backend
cp .env.example .env
```

### 2. Editar `.env` con tus valores

```env
PORT=3000
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/ID/TOKEN
ALLOWED_ORIGINS=https://tudominio.com,https://www.tudominio.com
```

### 3. Instalar dependencias

```bash
npm install
```

### 4. Iniciar el servidor

```bash
# Desarrollo (con hot-reload)
npm run dev

# Producción
npm start
```

---

## 📡 Endpoints

### `GET /`
Información de la API.

### `GET /api/health`
Health check para monitoreo.

**Respuesta:**
```json
{
  "success": true,
  "status": "online",
  "timestamp": "2026-06-11T21:00:00.000Z",
  "uptime": "120 segundos"
}
```

### `POST /api/track`
Registra la visita de un usuario.

**Headers:**
```
Content-Type: application/json
```

**Body (JSON):**
```json
{
  "page": "simulador",
  "action": "visita",
  "referer": "https://google.com",
  "formData": {
    "nombre": "Juan",
    "email": "juan@email.com"
  }
}
```

**Respuesta exitosa (200):**
```json
{
  "success": true,
  "message": "Datos registrados correctamente",
  "discord": "enviado"
}
```

**Error de validación (400):**
```json
{
  "success": false,
  "errors": [
    {
      "field": "page",
      "message": "El campo \"page\" debe ser un string"
    }
  ]
}
```

---

## 🔧 Ejemplo de uso desde el Frontend

```javascript
// Enviar datos de tracking al backend
async function trackVisit() {
  try {
    const response = await fetch('https://tu-backend.com/api/track', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        page: document.title || window.location.pathname,
        action: 'visita',
        referer: document.referrer || 'directo',
      }),
    });

    const data = await response.json();
    console.log('Tracking:', data);
  } catch (error) {
    console.error('Error de tracking:', error);
  }
}

// Ejecutar al cargar la página
trackVisit();
```

---

## 🔒 Seguridad

- **Helmet** — Headers HTTP seguros.
- **CORS** — Solo dominios autorizados.
- **Rate Limiting** — Previene abuso (global + por ruta).
- **Validación** — express-validator en todos los inputs.
- **Sanitización** — Escape de caracteres especiales.
- **Límite de payload** — 1MB máximo en body.

---

## 🌍 Despliegue

### Railway

1. Sube tu código a un repositorio de GitHub.
2. Conecta el repositorio en [Railway](https://railway.app).
3. Configura las variables de entorno en el dashboard.
4. Railway detectará `package.json` y ejecutará `npm start`.

### Render

1. Crea un nuevo **Web Service** en [Render](https://render.com).
2. Conecta tu repositorio.
3. **Build Command:** `npm install`
4. **Start Command:** `npm start`
5. Configura las variables de entorno.

### VPS (Hostinger, DigitalOcean, etc.)

```bash
# Conectar por SSH
ssh usuario@tu-servidor

# Clonar repositorio
git clone https://github.com/tu-usuario/simulador-backend.git
cd simulador-backend/backend

# Instalar dependencias
npm install --production

# Configurar .env
cp .env.example .env
nano .env

# Instalar PM2 globalmente
npm install -g pm2

# Iniciar con PM2
pm2 start src/server.js --name simulador-api

# Guardar configuración de PM2
pm2 save
pm2 startup
```

### Con Nginx (proxy inverso)

```nginx
server {
    listen 80;
    server_name api.tudominio.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

---

## 📝 Notas

- **ip-api.com** es gratuito con límite de 45 peticiones/minuto. Suficiente para la mayoría de proyectos pequeños-medianos.
- Si necesitas más capacidad, configura `ipinfo.io` con una API key en las variables de entorno.
- El rate limiter del endpoint `/api/track` permite máximo 5 peticiones por minuto por IP.
- Los datos se envían como **embeds** formateados en Discord para fácil lectura.

---

## 📄 Licencia

ISC
