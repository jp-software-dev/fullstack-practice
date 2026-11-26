# Full Stack Engineering Workspace 🌐

![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![TypeScript](https://img.shields.io/badge/typescript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![NodeJS](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/nestjs-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/laravel-%23FF2D20.svg?style=for-the-badge&logo=laravel&logoColor=white)
![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)

This repository is a comprehensive engineering workspace dedicated to Full Stack software development. It serves as a centralized, multi-language sandbox for testing architectures, building APIs, exploring new frameworks, and solidifying backend and frontend mechanics without polluting production environments.

## 🗂️ Repository Architecture & Scope

To maintain isolation between different runtime environments and package managers, this workspace is heavily modularized by technology. Each directory acts as an independent learning environment:

* **🖼️ Frontend Ecosystem:** 
  * `vanilla-web/`: Fundamental DOM manipulation, HTML5, CSS3, and raw JavaScript logic.
  * `react/`: Component-based architecture, hooks, and state management.
  * `angular/`: Enterprise-level frontend structures and TypeScript integration.
* **⚙️ Backend & APIs (JavaScript/TypeScript):** 
  * `node-js/`: Express servers, RESTful APIs, and asynchronous event-driven scripts.
  * `nest-js/`: Scalable backend applications utilizing decorators and dependency injection.
* **🐘 PHP Architecture:** 
  * `php/`: Core PHP mechanics, OOP, and raw database connections (PDO).
  * `laravel/`: MVC architecture, ORM (Eloquent), and routing.
* **☕ Object-Oriented Core:** 
  * `java/`: Strongly typed OOP fundamentals and algorithmic challenges.

## 💻 Tech Stack Highlights

* **Frontend:** HTML5, CSS3, JavaScript (ES6+), TypeScript, React, Angular, Bootstrap, Tailwind CSS.
* **Backend:** Node.js, NestJS, PHP, Laravel, Java, Flask.
* **Databases:** MySQL, SQLite.
* **Version Control & Tooling:** Git, GitHub, npm, Composer.

## 🚀 Getting Started & Execution Rules

Because this repository contains multiple isolated environments, **dependencies are not managed at the root level**. 

1. **Clone the repository:**
   ```bash
   git clone https://github.com/jp-software-dev/fullstack-practice.git
   ```

2. **Move into the environment you want to run** and install its own dependencies there (not at the root):

   | Environment | How to run it |
   | --- | --- |
   | `node-js/Backend-techstock/` | `npm install` → `npm start` (API on `http://localhost:4000/api/items`) |
   | `node-js/exercises-node.js/` | `node server.js` (plain `http` server on port 3000) |
   | `vanilla-web/frontend-techstock/` | Start the TechStock backend first, then open `index.html` in the browser |
   | `typescript/` | `npx tsc <file>.ts` → `node <file>.js` |
   | `nest-js/` | `npm install`, then compile and run the exercise with `npx tsc` / `node` |
   | `php/exercises-php/` | `php HolaMundo.php` |
   | `laravel/basic-api/` | Copy the controller and routes into a Laravel project (`composer create-project laravel/laravel`) and run `php artisan serve` |
   | `Java/` | From inside `Java/`: `javac Suma/SumCalculator.java` → `java Suma.SumCalculator`. From inside `Java/SecurityAnalyzer/`: `javac SecurityAnalyzer.java` → `java SecurityAnalyzer` |
   | `react/`, `Angular/` | Copy the component files into a project created with Vite (`npm create vite@latest`) or the Angular CLI (`ng new`) |

## 📚 How to Learn With This Repository

This workspace is where I apply and code everything I learn from the Full Stack courses I take. Every time I study a new technology or topic, the practice lands here, so the repository keeps growing along with my learning.

It is shared so anyone can use it as a guide. Each folder is small and focused on one technology, so you can study one layer of the stack at a time and then see how the layers connect.

> Comments, variable names and messages are mostly in **Spanish**.

### 🧭 Suggested path

| Step | Folder | What you will learn |
| --- | --- | --- |
| 1 | `vanilla-web/` | How a web page talks to an API with plain HTML, CSS and JavaScript: DOM manipulation, forms and `fetch` with GET, POST, PUT and DELETE. |
| 2 | `typescript/` | Static typing and problem solving: basic calculators plus classic algorithm exercises (Two Sum, Valid Anagram, Group Anagrams, Contains Duplicate, factorial) using `Map` and `Set`. |
| 3 | `node-js/` | Backend fundamentals: first a raw `http` server, then a REST API with Express organized in routes, controllers and models. |
| 4 | `react/` | Components and state with hooks (`useState`) through a task manager. |
| 5 | `Angular/` | Services, `HttpClient`, models and Signals connected to the same TechStock API. |
| 6 | `nest-js/` | Decorators, modules, controllers and dependency injection. |
| 7 | `php/` → `laravel/` | From plain PHP functions to a Laravel REST controller with typed responses and validation. |
| 8 | `Java/` | Strongly typed OOP and data structures, including a `HashMap`-based analyzer that flags suspicious IPs after repeated failed logins. |

### 🔗 Mini project: TechStock

Several folders build pieces of the same small product inventory app, so you can see a full stack working end to end:

* **Backend:** `node-js/Backend-techstock/`, an Express REST API with full CRUD at `/api/items`.
* **Frontend (vanilla):** `vanilla-web/frontend-techstock/` consumes that API with `fetch`.
* **Frontend (Angular):** `Angular/conexion-techstock/` consumes the same API with `HttpClient`.

Run the backend, then connect either frontend to it and watch the same data flow through both.

### 💡 Tips to get the most out of it

1. **Learn one layer at a time.** Master the frontend, then the backend, then connect them.
2. **Run it, then break it.** Change a route, a field or a status code and see what fails and why.
3. **Rebuild it in another stack.** Rewrite the TechStock API in NestJS or Laravel, or its frontend in React. It is the best way to compare technologies.
4. **Read the folder READMEs.** Some projects, like TechStock, include their own documentation.
5. **Follow along with your own course.** Use these folders as a reference while you study, then add your own version of each exercise.
6. **Keep your own notes** on what each technology does better than the others.

### 🤝 Feedback

Found a bug or have an idea for a new exercise? Open an issue or a pull request. Suggestions are welcome.
