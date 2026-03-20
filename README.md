# App-01 — Node Express WebApp

Aplicación web base construida con **Node.js + Express**, diseñada como punto de partida para un sistema de gestión de cartera de inversiones.

El proyecto expone:

-  Frontend estático (HTML, CSS, JS)
-  API REST de ejemplo
-  Sistema de logging a archivo
-  Estructura preparada para crecimiento modular

---

##  Objetivo del proyecto

Servir como base simple y ordenada para futuras funcionalidades:

- Ingreso de compras
- Ingreso de ventas
- Consulta de cartera
- Integración con base de datos
- Autenticación de usuarios

---

## Tecnologías utilizadas

- Node.js
- Express
- CORS
- dotenv
- PG
- Nodemon (desarrollo)

---
##  Instalación de librerias (paquetes)
npm install express cors dotenv pg
npm install nodemon --save-dev
---
##  Estructura del proyecto

```
app-01/
├── index.js                 # Punto de entrada principal
├── .env                     # Variables de entorno
├── package.json            # Configuración del proyecto
├── package-lock.json       # Lock de dependencias
├── .gitignore              # Archivos ignorados por Git
├── README.md               # Documentación del proyecto
│
├── docs/                   # Documentación adicional
├── logs/                   # Archivos de log
│   └── log.txt
│
├── public/                 # Frontend - archivos estáticos
│   ├── index.html
│   ├── principal.html
│   ├── css/
│   │   └── styles.css
│   └── js/
│       └── main.js
│
├── uploads/                # Archivos subidos por usuarios
│
├── precios-mercado/        # Datos de precios de mercado
│
└── src/                    # Backend - lógica del servidor
    ├── config/             # Configuración
    │   ├── env.js          # Configuración de variables de entorno
    │   └── database.js     # Configuración de base de datos
    │
    ├── controllers/        # Controladores de la API
    │   ├── inversionController.js
    │   ├── mercadoController.js
    │   └── ...
    │
    ├── routes/             # Definición de rutas
    │   ├── inversionRoutes.js
    │   ├── mercadoRoutes.js
    │   └── ...
    │
    ├── middlewares/        # Middleware personalizados
    │   ├── auth.js
    │   ├── validation.js
    │   └── logger.js
    │
    ├── services/           # Lógica de negocio
    │   ├── inversionService.js
    │   ├── mercadoService.js
    │   └── ...
    │
    ├── models/             # Modelos de datos
    │   ├── Inversion.js
    │   ├── Mercado.js
    │   └── ...
    │
    ├── sql/                # Scripts SQL
    │   ├── migrations/
    │   ├── seeds/
    │   └── queries.sql
    │
    └── utils/              # Utilidades reutilizables
        └── fileLogger.js
```


## Convenciones del proyecto

* `/public` → archivos visibles por el navegador
* `/src` → lógica del backend
* `/utils` → herramientas reutilizables
* `/middlewares` → lógica transversal (logging, auth, etc.)

---
## Ejecutar  proyecto

* `npm run dev` → Ejecutar en modo desarrollo
* `npm run start` → Ejecutar en modo producción

---

## Autor

Tomás Fuentes Milla