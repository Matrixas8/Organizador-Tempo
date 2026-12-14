# Tempo: kanban, backlog y roadmap

Versión para alojar en tu propia cuenta de Firebase, con inicio de sesión de Google y sincronización entre dispositivos. Usa el plan gratuito (Spark).

## Qué hay en esta carpeta

- `public/index.html`: la app completa.
- `public/firebase-config.js`: solo se usa si alojás la app fuera de Firebase Hosting.
- `firestore.rules`: reglas de seguridad. Cada usuario ve únicamente sus datos.
- `firebase.json` y `.firebaserc`: configuración del despliegue.
- `respaldo/tempo-respaldo.json`: tus datos actuales (tareas, sprints, hitos, épicas y materias) para importarlos.

## 1. Crear el proyecto en Firebase

1. Entrá a https://console.firebase.google.com con tu cuenta de Google y creá un proyecto (por ejemplo `tempo-matias`). Google Analytics no hace falta.
2. **Authentication** → Comenzar → Método de acceso → **Google** → Habilitar, elegí tu correo de asistencia y guardá.
3. **Firestore Database** → Crear base de datos → modo **producción** → ubicación `southamerica-east1` (São Paulo), que es la más cercana.
4. En la página principal del proyecto tocá el ícono **</>** para registrar una app web (cualquier nombre). No hace falta copiar nada: Firebase Hosting toma esa configuración solo.

## 2. Desplegar

Necesitás Node.js instalado.

```bash
npm install -g firebase-tools
firebase login
cd tempo-firebase
firebase use --add        # elegí tu proyecto (actualiza .firebaserc)
firebase deploy --only hosting,firestore:rules
```

Al terminar te muestra la dirección, del estilo `https://tempo-matias.web.app`.

## 3. Pasar tus datos

1. Abrí tu dirección y tocá **Entrar con Google**.
2. Andá a **Ajustes → Tus datos → Importar copia** y elegí `respaldo/tempo-respaldo.json`.
3. Listo: a partir de ahí se sincroniza solo en todos los dispositivos donde entres con esa cuenta.

Desde ese momento usá solo esta versión: la del enlace de claude.ai no se sincroniza con esta.

## Probar en tu computadora

```bash
firebase serve --only hosting
```

Abrí http://localhost:5000. El inicio de sesión funciona porque `localhost` ya está autorizado.

## Usarla solo con tu cuenta

Por defecto cualquier persona con cuenta de Google puede entrar y tener su propio tablero vacío (nadie ve los datos de otro). Si querés que solo entre tu cuenta, editá `firestore.rules` siguiendo el comentario del archivo y volvé a desplegar:

```bash
firebase deploy --only firestore:rules
```

## Actualizar la app

Reemplazá `public/index.html` por la versión nueva y ejecutá `firebase deploy --only hosting`. Tus datos no se tocan.

## Alojarla en otro lado (opcional)

Si preferís Vercel, Netlify o tu propio servidor, subí el contenido de `public/`, completá `public/firebase-config.js` con la configuración de tu app web y agregá tu dominio en **Authentication → Configuración → Dominios autorizados**.

## Diferencias con la versión de claude.ai

- Las sugerencias de estimación y DoD basadas en tu historial siguen funcionando. El botón "Pedir sugerencia a Claude" no aparece, porque depende de claude.ai.
- Al cerrar sesión se borra la copia local del navegador; tus datos quedan en tu cuenta.
- La imagen de fondo que subas se guarda solo en el navegador donde la cargaste.
