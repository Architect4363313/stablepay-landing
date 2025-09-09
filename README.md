StablePay Landing Page

Sitio estático (HTML) listo para publicarse en GitHub Pages.

Publicación rápida con GitHub Pages (recomendado)
- Este repositorio incluye un workflow de GitHub Actions que publica automáticamente a GitHub Pages al hacer push a `main`.

Pasos
1) Crea un repositorio vacío en GitHub (público o privado).
2) En tu terminal, dentro de esta carpeta:

   git init -b main
   git add .
   git commit -m "Initial commit: landing"
   # Sustituye <TU_USUARIO>/<TU_REPO>
   git remote add origin git@github.com:<TU_USUARIO>/<TU_REPO>.git
   git push -u origin main

3) Abre Settings → Pages en GitHub y confirma que la fuente es "GitHub Actions". El workflow "Deploy static site to GitHub Pages" generará la URL.

Estructura
- `index.html`: Landing proporcionada.
- `.github/workflows/pages.yml`: Workflow para desplegar a Pages.

Personalización
- Sustituye textos, imágenes y enlaces a redes según necesites.
- Para dominio propio: Settings → Pages → Custom domain (opcional).

© 2024 StablePay. Todos los derechos reservados.
