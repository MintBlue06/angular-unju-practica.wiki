Si la rama del **Pull Request** está en el mismo repositorio, probarla es muy sencillo porque no tenés que traer nada de un fork externo.  

📌 Flujo paso a paso:  

1. **Verificá el nombre de la rama del PR**  
   En GitHub, el PR indica algo como:  
   *“merge `feature/seguridad-validaciones-phishing` into `develop`”*.  
   Eso significa que la rama `feature/seguridad-validaciones-phishing` ya existe en tu remoto (`origin`).  

2. **Traé la rama a tu entorno local**  
   ```bash
   git fetch origin feature/seguridad-validaciones-phishing
   ```  
   Esto baja la rama desde el remoto.  

3. **Entrá a esa rama para probarla**  
   ```bash
   git switch feature/seguridad-validaciones-phishing
   ```  
   Ahora tu entorno local está exactamente en el mismo estado que el código del PR.  

4. **Probá el proyecto**  
   - Levantá tu servidor local (`ng serve`).  
   - Corré tests si los tenés (`ng test`).  
   - Revisá los cambios en el navegador.  

5. **Volvé a tu rama principal cuando termines**  
   ```bash
   git switch develop
   ```  

👉 En resumen: si el PR viene de una rama del mismo repo, basta con hacer `git fetch` y `git switch` de esa rama. No necesitás usar el número del PR ni agregar remotos extra.  