Para que GitHub muestre **tus datos en cada commit** y además aparezcas como **colaborador en el repositorio**, hay dos cosas clave que vos y tus compañeros deben configurar:

---

### 📌 1. Configurar nombre y correo en Git
Cada uno debe tener su identidad configurada en su máquina, y ese correo debe estar asociado a su cuenta de GitHub:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tuemail@ejemplo.com"
```

👉 Ese `user.email` tiene que coincidir con el correo que está registrado en GitHub (el que aparece en *Settings > Emails*).  
Si usan otro correo, los commits se verán como “unverified” y no se vinculan al perfil.

---

### 📌 2. Hacer commits con su propia cuenta
- Cada integrante debe **hacer commits y subirlos (`git push`)** con su identidad configurada.  
- Si vos subís el código de todos, GitHub te cuenta solo a vos como autor.  
- Para que aparezcan como colaboradores, cada uno debe subir sus cambios desde su propia máquina o hacer Pull Requests.

---

### 📌 3. Verificación en GitHub
- Una vez que sus commits estén en la rama principal (`main` o `develop`), GitHub los mostrará en la pestaña **Contributors** del repo.  
- Además, en cada commit se verá el nombre y correo del autor, vinculado al perfil de GitHub.

---

✅ En resumen:  
- Configurar `user.name` y `user.email` correctamente.  
- Hacer commits y `push` con su propia cuenta.  
- Mergearlos en la rama principal.  

Así GitHub muestra tanto los datos de cada commit como la lista de colaboradores en el repo.