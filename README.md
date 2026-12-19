# Gastos de la casa

Página para anotar los gastos del mes y tacharlos cuando se pagan.
Los datos se guardan en Firebase (gratis), así que cualquiera que abra la página ve lo mismo.

## 1. Crear la base de datos en Firebase (5 min)

1. Entra a https://console.firebase.google.com con tu cuenta de Google y pulsa **Crear un proyecto** (ponle por ejemplo `gastos-casa`; Google Analytics lo puedes desactivar).
2. En el menú izquierdo: **Compilación → Realtime Database → Crear base de datos**.
   - Ubicación: la que venga por defecto.
   - Elige **Comenzar en modo de prueba** y luego **Habilitar**.
3. Ve a la pestaña **Reglas** de la base de datos y deja esto (el modo de prueba se vence a los 30 días):

   ```json
   {
     "rules": {
       "meses": { ".read": true, ".write": true }
     }
   }
   ```
   Pulsa **Publicar**.
4. Copia el link de la base de datos (arriba en la pestaña Datos) y ponlo en `databaseURL` dentro de `index.html`. Con eso basta. Opcional: ve al engranaje ⚙️ → **Configuración del proyecto** → abajo en "Tus apps" pulsa el ícono **</>** (Web), ponle un nombre y registra la app (no marques Hosting).
5. Firebase te muestra un bloque `const firebaseConfig = { ... }`. Copia esos valores y pégalos en `index.html`, en la parte que dice **PEGA AQUÍ LA CONFIGURACIÓN**. Fíjate que venga `databaseURL`; si no aparece, cópiala desde la página de Realtime Database (es algo como `https://gastos-casa-default-rtdb.firebaseio.com`).

> Esos valores no son secretos: Firebase está pensado para que vayan en la página.

## 2. Publicarla en GitHub Pages

1. Crea un repositorio nuevo en https://github.com/new (por ejemplo `gastos-casa`, público).
2. Sube `index.html` (botón **Add file → Upload files**, o con git).
3. En el repositorio: **Settings → Pages → Branch: `main` / `(root)` → Save**.
4. En un minuto queda en `https://TU-USUARIO.github.io/gastos-casa/`. Ese link es el que compartes con tu casa.

Con git, desde esta carpeta:

```powershell
git init
git add index.html README.md
git commit -m "Página de gastos"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/gastos-casa.git
git push -u origin main
```

## Cómo se usa

- **Agregar**: escribe el gasto y el monto, y pulsa *Agregar*.
- **Tachar**: marca la casilla cuando ya se pagó (todos lo ven al instante).
- **Eliminar**: la × a la derecha.
- **Períodos**: cada período va del 19 (día de pago) al 18 del mes siguiente. Se cambia con las flechas ‹ ›. En un período vacío aparece *Copiar gastos del período anterior*, que trae la misma lista sin tachar.

## Ojo

Con esas reglas, cualquiera que tenga el link puede editar la lista. Para una casa suele bastar con no publicar el link en otro lado. Si después quieres que solo ustedes puedan editar, se puede agregar inicio de sesión con Google en Firebase.
