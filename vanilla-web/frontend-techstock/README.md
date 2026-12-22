**`vanilla-web/frontend-techstock/README.md`**

```markdown
# Interfaz de TechStock: cliente frontend 💻

![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
![Bootstrap](https://img.shields.io/badge/bootstrap-%238511FA.svg?style=for-the-badge&logo=bootstrap&logoColor=white)

Esta carpeta contiene la interfaz interactiva del sistema de inventario TechStock. Está hecha por completo con JavaScript puro y muestra la manipulación dinámica del DOM y la carga asíncrona de datos sin frameworks pesados.

## 🗂️ Arquitectura y alcance

El frontend es ligero y consume directamente la API REST:

* **`index.html`**: Estructura semántica y rejillas adaptables con Bootstrap 5.
* **`style.css`**: Ajustes visuales propios.
* **`app.js`**: Lógica del cliente que usa la `Fetch API` nativa para comunicarse con el backend en Node.js y mostrar los datos.

## 💻 Tecnologías destacadas

* **Estructura y estilos:** HTML5, CSS3, Bootstrap 5 (por CDN).
* **Lógica:** JavaScript puro (ES6+), Async/Await, Fetch API.

## 🚀 Primeros pasos y reglas de ejecución

Este cliente necesita el servidor **Backend-techstock** activo en `localhost:4000` para obtener el inventario.

1. **Comprueba que el backend esté en ejecución** en otra terminal.
2. **Abre la interfaz:**
   * Abre `index.html` directamente en el navegador.
   * *Forma recomendada:* clic derecho sobre `index.html` en VS Code y elige **Open with Live Server** para recargar automáticamente al programar.