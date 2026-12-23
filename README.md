# Full Stack Workspace 🌐

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/laravel-%23FF2D20.svg?style=for-the-badge&logo=laravel&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)

This repository is a workspace dedicated to Full Stack software development. It works as a centralized, multi-language environment to test architectures, build APIs, explore frameworks and reinforce backend and frontend mechanics without affecting production projects.

## 🗂️ Repository architecture and scope

To isolate the different runtime environments and package managers, the workspace is split by technology. Each folder works as an independent learning environment:

* **🖼️ Frontend:**
  * `vanilla-web/`: DOM manipulation, HTML5, CSS3 and plain JavaScript.
  * `react/`: component architecture, hooks and state management.
  * `angular/`: enterprise frontend structures and TypeScript integration.
* **⚙️ Backend and APIs (JavaScript and TypeScript):**
  * `node-js/`: Express servers, REST APIs and event-driven asynchronous scripts.
  * `nest-js/`: scalable backend applications with decorators and dependency injection.
* **🐘 PHP architecture:**
  * `php/`: PHP fundamentals, object-oriented programming and database connections (PDO).
  * `laravel/`: MVC architecture, ORM (Eloquent) and routing.
* **☕ Object orientation:**
  * `java/`: OOP fundamentals with strong typing and algorithm challenges.

## 💻 Featured technologies

* **Frontend:** HTML5, CSS3, JavaScript (ES6+), TypeScript, React, Angular, Bootstrap, Tailwind CSS.
* **Backend:** Node.js, NestJS, PHP, Laravel, Java, Flask.
* **Databases:** MySQL, SQLite.
* **Version control and tools:** Git, GitHub, npm, Composer.

## 🚀 Getting started and execution rules

Since the repository contains several isolated environments, **dependencies are not managed at the root**.

1. **Clone the repository:**
   ```bash
   git clone https://github.com/jp-software-dev/fullstack-practice.git
   ```

2. **Enter the environment you want to run** and install its dependencies there (not at the root):

   | Environment | How to run it |
   | --- | --- |
   | `node-js/Backend-techstock/` | `npm install` → `npm start` (API at `http://localhost:4000/api/items`) |
   | `node-js/exercises-node.js/` | `node server.js` (simple `http` server on port 3000) |
   | `vanilla-web/frontend-techstock/` | Start the TechStock backend first and open `index.html` in the browser |
   | `typescript/` | `npx tsc <file>.ts` → `node <file>.js` |
   | `nest-js/` | `npm install`, then compile and run the exercise with `npx tsc` / `node` |
   | `php/exercises-php/` | `php HolaMundo.php` |
   | `laravel/basic-api/` | Copy the controller and routes into a Laravel project (`composer create-project laravel/laravel`) and run `php artisan serve` |
   | `Java/` | Inside `Java/`: `javac Suma/SumCalculator.java` → `java Suma.SumCalculator`. Inside `Java/SecurityAnalyzer/`: `javac SecurityAnalyzer.java` → `java SecurityAnalyzer` |
   | `react/`, `Angular/` | Copy the components into a project created with Vite (`npm create vite@latest`) or with the Angular CLI (`ng new`) |

## 📚 How to learn with this repository

In this workspace I apply and code what I learn in my Full Stack courses. Every time I study a new technology or topic, the practice ends up here, so the repository grows together with my learning.

I share it so anyone can use it as a guide. Each folder is small and focused on one technology, so you can study one layer at a time and then see how they connect.

> Comments, variable names and messages are mostly in **Spanish**.

### 🧭 Suggested path

| Step | Folder | What you will learn |
| --- | --- | --- |
| 1 | `vanilla-web/` | How a page talks to an API using plain HTML, CSS and JavaScript: DOM, forms and `fetch` with GET, POST, PUT and DELETE. |
| 2 | `typescript/` | Static typing and problem solving: basic calculators and classic algorithm exercises (Two Sum, Valid Anagram, Group Anagrams, Contains Duplicate, factorial) with `Map` and `Set`. |
| 3 | `node-js/` | Backend fundamentals: first a simple `http` server and then a REST API with Express organized into routes, controllers and models. |
| 4 | `react/` | Components and state with hooks (`useState`) through a task manager. |
| 5 | `Angular/` | Services, `HttpClient`, models and Signals connected to the same TechStock API. |
| 6 | `nest-js/` | Decorators, modules, controllers and dependency injection. |
| 7 | `php/` → `laravel/` | From plain PHP functions to a Laravel REST controller with typed responses and validation. |
| 8 | `Java/` | OOP with strong typing and data structures, including a `HashMap`-based analyzer that flags suspicious IPs after several failed logins. |

### 🔗 Mini project: TechStock

Several folders build parts of the same small inventory app, to see a full stack project working from start to finish:

* **Backend:** `node-js/Backend-techstock/`, a REST API with Express and full CRUD at `/api/items`.
* **Frontend (plain JavaScript):** `vanilla-web/frontend-techstock/` consumes that API with `fetch`.
* **Frontend (Angular):** `Angular/conexion-techstock/` consumes the same API with `HttpClient`.

Run the backend, connect either frontend and watch the same data in both.

### 💡 Tips to get the most out of it

1. **Learn one layer at a time.** Master the frontend, then the backend, and then connect them.
2. **Run it, then break it.** Change a route, a field or a status code and watch what fails and why.
3. **Rebuild it with another technology.** Rewrite the TechStock API in NestJS or Laravel, or its frontend in React. It is the best way to compare.
4. **Read the folder READMEs.** Some projects, such as TechStock, have their own documentation.
5. **Follow along with your own course.** Use these folders as a reference while you study and add your own version of each exercise.
6. **Keep your own notes** about what each technology does better than the others.

### 🤝 Feedback

Found a bug or have an idea for another exercise? Open an *issue* or a pull request. Suggestions are welcome.
