# Vértigo Orbital · versión app

Sube **todo el contenido de esta carpeta a la raíz del repositorio** (sustituyendo el index.html que hay ahora). Vercel lo publica tal cual, sin configurar nada.

- `index.html`: el juego, con Three.js y las fuentes en local para que funcione sin conexión.
- `manifest.webmanifest`, `icons/`: nombre, icono del Fénix, pantalla completa y horizontal.
- `sw.js`: guarda el juego en el móvil. La página siempre se pide primero a internet, así que cada vez que subas cambios llegan solos al abrir la app.
- `vercel.json`: evita que Vercel guarde en caché la página y el service worker.

## Instalar en Android (Chrome)
Abre la web, pulsa **Instalar app** en el menú del juego (o menú ⋮ → *Instalar aplicación*). Se abre desde el icono, a pantalla completa y en horizontal.

## Instalar en iPhone (Safari)
Pulsa **Compartir** (el cuadrado con la flecha) → **Añadir a pantalla de inicio**. Ábrelo desde el icono. iPhone no deja bloquear el giro: si lo tienes en vertical, el juego se muestra girado para que lo juegues en horizontal.

Si ya habías creado un acceso directo antes, bórralo y vuelve a instalarlo después de subir estos archivos.
