# API de TechStock: servicios de backend ⚙️

![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/express.js-%23404d59.svg?style=for-the-badge&logo=express&logoColor=%2361DAFB)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

Esta carpeta contiene la API REST del sistema de inventario TechStock. Es el motor central de datos: procesa las operaciones CRUD y expone los puntos de acceso para el cliente frontend.

## 🗂️ Arquitectura y alcance

El backend usa una arquitectura por capas inspirada en MVC para separar responsabilidades:

* **`src/routes/`**: Definición de rutas y métodos HTTP (GET, POST, PUT, DELETE).
* **`src/controllers/`**: Lógica de negocio, validación de solicitudes y formato de respuestas.
* **`src/models/`**: Capa de datos simulada (arreglos en memoria), pensada para migrar después a una base relacional como MySQL.

## 💻 Tecnologías destacadas

* **Entorno de ejecución:** Node.js
* **Framework:** Express.js
* **Middlewares:** CORS (intercambio de recursos entre orígenes) y el analizador JSON de Express
* **Arquitectura:** API REST

## 🚀 Primeros pasos y reglas de ejecución

El backend funciona de forma independiente en el puerto `4000`. 

1. **Instala las dependencias:**
   ```bash
   cd node-js/Backend-techstock
   npm install
   ```

2. **Inicia el servidor:**
   ```bash
   npm start
   ```
   La API queda disponible en `http://localhost:4000/api/items`.

### Endpoints

| Método | Ruta | Qué hace |
| --- | --- | --- |
| GET | `/api/items` | Lista los productos |
| POST | `/api/items` | Crea un producto |
| PUT | `/api/items/:id` | Actualiza un producto |
| DELETE | `/api/items/:id` | Elimina un producto |

> Los datos viven en memoria: se reinician cada vez que apagas el servidor.
