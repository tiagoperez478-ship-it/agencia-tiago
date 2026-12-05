# TP Studio - Agencia de Desarrollo Web y Marketing Digital

Sitio web institucional desarrollado para **TP Studio**, un estudio enfocado en diseño y desarrollo web, maquetación responsiva y optimización de experiencias digitales.

## Enlaces del proyecto

- **Repositorio GitHub:** https://github.com/tiagoperez478-ship-it/agencia-tiago

## Tecnologías y metodologías

- **HTML5 semántico y SEO On-Page:** cinco páginas con títulos y meta descriptions específicas, jerarquía de encabezados y atributos alternativos descriptivos.
- **SCSS modular:** estilos organizados en partials por responsabilidad. `scss/main.scss` es el único punto de entrada.
- **CSS Grid y Flexbox:** maquetación mobile-first con breakpoints para tablet (768 px) y escritorio (1024 px).
- **Bootstrap 5.3:** navbar responsiva y carrusel.
- **AOS:** animaciones al desplazarse por las páginas.
- **Accesibilidad:** contraste de texto, textos alternativos, foco visible y respeto por la preferencia de movimiento reducido.

## Estructura del proyecto

```text
agencia-tiago/
├── index.html
├── pages/
│   ├── contacto.html
│   ├── proyectos.html
│   ├── servicios.html
│   └── sobre-mi.html
├── Imagenes/
│   ├── foto-perfil-tp-studio.jpg
│   └── marketing-digital.jpg
├── scss/
│   ├── main.scss
│   ├── utilities/
│   │   ├── _variables.scss
│   │   └── _mixins.scss
│   ├── base/
│   │   ├── _reset.scss
│   │   └── _typography.scss
│   ├── layout/
│   │   ├── _header.scss
│   │   ├── _main.scss
│   │   └── _footer.scss
│   └── components/
│       ├── _cards.scss
│       ├── _carousel.scss
│       ├── _buttons.scss
│       ├── _forms.scss
│       └── _animations.scss
├── styles/
│   └── styles.css
└── README.md
```

## Compilar los estilos

El archivo `scss/main.scss` importa todos los partials. Para instalar Sass y generar la hoja CSS que utilizan las páginas, ejecutar desde la carpeta `agencia-tiago`:

```bash
npm install
npm run build:css
```

Durante el desarrollo se puede mantener la compilación automática con:

```bash
npm run watch:css
```

**Importante:** editar los archivos SCSS dentro de `scss/`; `styles/styles.css` es el archivo compilado que consume el navegador.
