Lo único que deben hacer es **clonar el repositorio** y ya van a tener la misma estructura que vos generaste con `ng new`.  

---

### 📌 Pasos para ellos
1. Clonar el repo:
   ```bash
   git clone https://github.com/tuusuario/practica-unju-angular.git
   cd practica-unju-angular
   ```
2. Instalar dependencias:
   ```bash
   npm install
   ```
   👉 Esto descarga todo lo que está listado en `package.json` (Angular, Bootstrap, etc.).
3. Levantar el proyecto:
   ```bash
   ng serve
   ```
   y abrir en el navegador `http://localhost:4200`.

---

### ✅ Recomendación
- Si querés simular un flujo de equipo más real, podés pedirles que trabajen en ramas `feature/puntoX` y luego hagan **pull request** hacia `develop`.  
- Si solo están practicando, con clonar y correr `npm install` ya es suficiente.  

---

En resumen: **sí, solo clonar y hacer `npm install`**. Después cada uno puede crear sus componentes en ramas separadas o directamente en `develop`.  