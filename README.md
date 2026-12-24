# Mentefit

Juegos mentales sin publicidad: sudoku, cálculo y derivadas, crucigrama matemático, KenKen, Kakuro, cuadrado mágico, misterio y 2048.

## Archivos (todos en la raíz del repositorio)
- `index.html`: la app completa
- `manifest.webmanifest` y `sw.js`: instalación y uso sin conexión
- `icon-180.png`, `icon-192.png`, `icon-512.png`: iconos

## Probar en un ordenador
Doble clic en `index.html`. Para probar la instalación: `python -m http.server 8000` en la carpeta y abrir `http://localhost:8000`.

## Publicar con GitHub Pages
1. En github.com: **New repository** (por ejemplo `mentefit`), **Public**, **Create repository**.
2. **uploading an existing file** (o **Add file > Upload files**): arrastra los archivos descomprimidos y pulsa **Commit changes**.
3. **Settings > Pages > Build and deployment**: **Deploy from a branch**, rama `main`, carpeta `/ (root)`, **Save**.
4. Espera unos minutos y abre `https://TU-USUARIO.github.io/mentefit/`.

## Instalar en el móvil
- Android (Chrome): menú ⋮ > **Añadir a pantalla de inicio** o **Instalar aplicación**.
- iPhone (Safari): **Compartir** > **Añadir a pantalla de inicio**.

## Actualizar
Sube el `index.html` nuevo con **Add file > Upload files** y haz **Commit**. Abre la app con conexión para recibir el cambio. Los récords se guardan en el móvil y se conservan mientras no cambie la dirección.
