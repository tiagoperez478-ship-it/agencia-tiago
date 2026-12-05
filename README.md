# TP Studio — Agencia de Desarrollo Web y Marketing Digital

Sitio web institucional de cinco páginas desarrollado con HTML5 semántico, Bootstrap 5.3, Sass/SCSS modular y AOS.

## Tecnologías
- HTML5 semántico y metadatos SEO por página.
- Sass/SCSS con arquitectura de partials y `@use`.
- Bootstrap 5.3 mediante CDN (navbar responsive y componentes).
- AOS para animaciones al desplazarse y animaciones CSS nativas.
- CSS Grid, Flexbox y media queries para mobile, tablet y desktop.

## Estructura
```text
TP-Studio/
├── index.html
├── pages/
│   ├── contacto.html
│   ├── proyectos.html
│   ├── servicios.html
│   └── sobre-mi.html
├── assets/
│   ├── foto-perfil-tp-studio.jpg
│   └── marketing-digital.jpg
├── scss/
│   ├── utilities/
│   ├── base/
│   ├── layout/
│   ├── components/
│   └── main.scss
├── styles/
│   └── styles.css
├── package.json
├── netlify.toml
└── README.md
```

## Instalación y compilación
Se necesita Node.js LTS. Desde la terminal, ubicada en la raíz del proyecto:

```bash
npm install
npm run build:css
```

En Windows PowerShell, si la política de ejecución bloquea `npm.ps1`, usar `npm.cmd install` y `npm.cmd run build:css`.

Para recompilar automáticamente mientras se editan los archivos SCSS:

```bash
npm run watch:css
```

El navegador utiliza `styles/styles.css`; no interpreta SCSS directamente. Cada cambio en `scss/` debe compilarse antes de publicar. `scss/main.scss` contiene únicamente imports `@use`.

## Publicación en Netlify
El proyecto incluye `netlify.toml` para publicar el sitio estático desde la raíz. Para desplegarlo, iniciar sesión en Netlify, importar el repositorio público de GitHub y usar la configuración indicada en ese archivo.

**URL de producción:** pendiente de realizar el despliegue en una cuenta de Netlify y copiar aquí la URL pública generada.

## Repositorio
**GitHub:** https://github.com/tiagoperez478-ship-it/agencia-tiago

## Sitio publicado
https://agencia-tiago.netlify.app
