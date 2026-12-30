ROAD TO GREATNESS — ARCHIVOS DE LA APP

Incluye:
- index.html: aplicación principal.
- manifest.json: configuración de instalación como PWA.
- sw.js: caché offline y actualización de recursos.
- icon.png: icono derivado del logo elegido.

IDIOMAS
La interfaz ofrece Español, English y Français. El idioma se puede elegir en el formulario inicial y cambiar después en Cuenta > Idioma. El tutorial, la navegación, los formularios, los avisos y los textos de la aplicación se adaptan al idioma seleccionado. Los datos escritos por la persona usuaria (por ejemplo, mensajes de chat o nombres personalizados) se mantienen tal como fueron introducidos.

ACTUALIZACIÓN
El service worker usa la caché rtg-v7 para que los dispositivos descarten la versión anterior de recursos al activar esta entrega.

PUBLICACIÓN
Sube los cuatro archivos a la misma carpeta de tu alojamiento web, en un servidor HTTPS. Para actualizar una instalación ya existente, sustituye los archivos y vuelve a abrir la app con conexión a internet para que el nuevo service worker se active.
