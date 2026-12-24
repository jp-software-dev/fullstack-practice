# Espacio de práctica Full Stack 🌐

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/laravel-%23FF2D20.svg?style=for-the-badge&logo=laravel&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)

Este repositorio es mi espacio personal de práctica Full Stack: aquí pruebo tecnologías, construyo APIs y ejercicios y voy armando mi **arsenal técnico**, sin afectar proyectos en producción. No es un proyecto cerrado: crece conforme practico nuevas herramientas.

## 🗂️ Arquitectura y alcance del repositorio

Para aislar los distintos entornos de ejecución y gestores de paquetes, el espacio está dividido por tecnología. Cada carpeta funciona como un entorno de práctica independiente:

* **🖼️ Frontend:**
  * `vanilla-web/`: manipulación del DOM, HTML5, CSS3 y JavaScript puro.
  * `react/`: arquitectura por componentes, hooks y manejo de estado.
  * `Angular/`: estructuras de frontend empresarial e integración con TypeScript.
* **⚙️ Backend y APIs (JavaScript y TypeScript):**
  * `node-js/`: servidores Express, APIs REST y scripts asíncronos basados en eventos.
  * `nest-js/`: aplicaciones backend escalables con decoradores e inyección de dependencias.
* **🐘 Arquitectura PHP:**
  * `php/`: fundamentos de PHP, programación orientada a objetos y conexiones a base de datos (PDO).
  * `laravel/`: arquitectura MVC, ORM (Eloquent) y rutas.
* **☕ Orientación a objetos:**
  * `Java/`: fundamentos de POO con tipado fuerte y retos de algoritmos.

## 💻 Arsenal técnico

* **Frontend:** HTML5, CSS3, JavaScript (ES6+), TypeScript, React, Angular, Bootstrap, Tailwind CSS.
* **Backend:** Node.js, NestJS, PHP, Laravel, Java, Flask.
* **Bases de datos:** MySQL, SQLite.
* **Control de versiones y herramientas:** Git, GitHub, npm, Composer.

## 🚀 Primeros pasos y reglas de ejecución

Como el repositorio contiene varios entornos aislados, **las dependencias no se administran en la raíz**.

1. **Clona el repositorio:**
   ```bash
   git clone https://github.com/jp-software-dev/fullstack-practice.git
   ```

2. **Entra al entorno que quieras ejecutar** e instala ahí sus dependencias (no en la raíz):

   | Entorno | Cómo ejecutarlo |
   | --- | --- |
   | `node-js/Backend-techstock/` | `npm install` → `npm start` (API en `http://localhost:4000/api/items`) |
   | `node-js/exercises-node.js/` | `node server.js` (servidor `http` simple en el puerto 3000) |
   | `vanilla-web/frontend-techstock/` | Inicia primero el backend de TechStock y abre `index.html` en el navegador |
   | `typescript/` | `npx tsc <archivo>.ts` → `node <archivo>.js` |
   | `nest-js/` | `npm install`, luego compila y ejecuta el ejercicio con `npx tsc` / `node` |
   | `php/exercises-php/` | `php HolaMundo.php` |
   | `laravel/basic-api/` | Copia el controlador y las rutas a un proyecto Laravel (`composer create-project laravel/laravel`) y ejecuta `php artisan serve` |
   | `Java/` | Dentro de `Java/`: `javac Suma/SumCalculator.java` → `java Suma.SumCalculator`. Dentro de `Java/SecurityAnalyzer/`: `javac SecurityAnalyzer.java` → `java SecurityAnalyzer` |
   | `react/`, `Angular/` | Copia los componentes a un proyecto creado con Vite (`npm create vite@latest`) o con Angular CLI (`ng new`) |

## 🧭 Qué hay en cada carpeta

| Carpeta | Qué practico |
| --- | --- |
| `vanilla-web/` | Cómo una página habla con una API usando HTML, CSS y JavaScript puros: DOM, formularios y `fetch` con GET, POST, PUT y DELETE. |
| `typescript/` | Tipado estático y resolución de problemas: calculadoras básicas y ejercicios clásicos de algoritmos (Two Sum, Valid Anagram, Group Anagrams, Contains Duplicate, factorial) con `Map` y `Set`. |
| `node-js/` | Fundamentos de backend: un servidor `http` simple y una API REST con Express organizada en rutas, controladores y modelos. |
| `react/` | Componentes y estado con hooks (`useState`) mediante un gestor de tareas. |
| `Angular/` | Servicios, `HttpClient`, modelos y Signals conectados a la misma API de TechStock. |
| `nest-js/` | Decoradores, módulos, controladores e inyección de dependencias. |
| `php/` → `laravel/` | De funciones en PHP puro a un controlador REST de Laravel con respuestas tipadas y validación. |
| `Java/` | POO con tipado fuerte y estructuras de datos, incluido un analizador basado en `HashMap` que marca IP sospechosas tras varios accesos fallidos. |

### 🔗 Miniproyecto: TechStock

Varias carpetas construyen partes de la misma pequeña app de inventario, para ver un proyecto full stack funcionando de principio a fin:

* **Backend:** `node-js/Backend-techstock/`, una API REST con Express y CRUD completo en `/api/items`.
* **Frontend (JavaScript puro):** `vanilla-web/frontend-techstock/` consume esa API con `fetch`.
* **Frontend (Angular):** `Angular/conexion-techstock/` consume la misma API con `HttpClient`.

Ejecuta el backend, conecta cualquiera de los dos frontends y observa los mismos datos en ambos.

> Los comentarios, nombres de variables y mensajes están en su mayoría en **español**.

### 🤝 Comentarios

¿Encontraste un error o tienes una idea? Abre un *issue* o un pull request. Las sugerencias son bienvenidas.
