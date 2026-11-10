APP HTA - GitHub Pages
Servicio de Cardiología - Hospital Alemán

ARCHIVOS
- index.html
- manifest.webmanifest
- sw.js
- icon-192.png
- icon-512.png

CÓMO PUBLICAR EN GITHUB PAGES

1. Crear una cuenta en https://github.com si todavía no tiene una.
2. Crear un repositorio nuevo, por ejemplo:
   app-hta
3. Subir a la raíz del repositorio los cinco archivos de esta carpeta.
4. En GitHub abrir:
   Settings > Pages
5. En "Build and deployment":
   Source: Deploy from a branch
   Branch: main
   Folder: / (root)
6. Presionar Save.
7. GitHub mostrará una dirección similar a:
   https://SU-USUARIO.github.io/app-hta/

EN IPAD / IPHONE
1. Abrir esa URL en Safari.
2. Tocar Compartir (cuadrado con flecha hacia arriba).
3. Elegir "Añadir a pantalla de inicio".
4. Confirmar "Añadir".

La app queda con icono propio y puede funcionar offline después de la primera carga correcta.

NOTA
Si se actualiza index.html en GitHub, conviene cambiar el nombre del CACHE dentro de sw.js
(por ejemplo, de v1 a v2) para forzar la actualización de la versión instalada.
