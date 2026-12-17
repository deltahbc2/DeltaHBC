<p align="center">
  <img src="docs/readme/deltahbc-banner.jpg" alt="DeltaHBC: tecnología con impacto social" width="100%">
</p>

<p align="center">
  <img alt="Astro" src="https://img.shields.io/badge/Astro-7-FF5D01?logo=astro&logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-22.12%2B-339933?logo=nodedotjs&logoColor=white">
  <img alt="Sitio" src="https://img.shields.io/badge/Sitio-deltahbc.com-4F5BD5">
</p>

<h1 align="center">DeltaHBC</h1>

<p align="center">
  <strong>Transformando realidades y generando impacto.</strong><br>
  Sitio web de DeltaHBC, una startup tecnológica enfocada en resolver problemas de alto impacto social con soluciones digitales.
</p>

<p align="center">
  <a href="https://deltahbc.com"><strong>Sitio en vivo</strong></a> ·
  <a href="https://github.com/deltahbc2/DeltaHBC"><strong>Repositorio</strong></a> ·
  <a href="mailto:contacto@deltahbc.com"><strong>contacto@deltahbc.com</strong></a>
</p>

## Vista general

Landing page de una sola página construida con **Astro** y **Tailwind CSS**, con diseño oscuro, responsive y orientado a SEO. Presenta quiénes somos, los proyectos destacados, al equipo y un formulario de contacto.

<table>
  <tr>
    <td align="center" colspan="2">
      <img src="docs/readme/inicio.png" alt="Sección de inicio del sitio de DeltaHBC" width="100%">
      <br><sub>Inicio — “Transformando realidades y generando impacto”</sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <img src="docs/readme/proyectos.png" alt="Sección de proyectos destacados" width="100%">
      <br><sub>Proyectos destacados — Regionerate, EasyTalk, IEEPCNL y Skillpath</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/readme/equipo.png" alt="Sección de equipo de DeltaHBC" width="100%">
      <br><sub>Equipo</sub>
    </td>
    <td align="center" width="50%">
      <img src="docs/readme/contacto.png" alt="Sección de contacto y formulario" width="100%">
      <br><sub>Contacto</sub>
    </td>
  </tr>
</table>

## ¿Qué incluye?

- **Hero** con mensaje principal, llamadas a la acción (`Ver Proyectos` y `Contáctanos`) e ilustración.
- **Sobre DeltaHBC** con los pilares de la startup: impacto, innovación y propósito.
- **Proyectos destacados** con tarjetas enlazadas a cada proyecto, imagen, descripción y tecnologías:
  - [Regionerate](https://regionerate.vercel.app/) — mapa interactivo de especies nativas de Nuevo León.
  - [EasyTalk](https://deltahbc2.github.io/EasyTalk/) — dispositivo de comunicación con Arduino y Telegram.
  - [IEEPCNL](https://mi-colonia-participa.vercel.app/) — plataforma de participación ciudadana.
  - [Skillpath](https://github.com/deltahbc2/Skillpath) — aprendizaje y onboarding con IA.
- **Equipo** con César Oliva (Frontend Developer), André Anzures (Backend Developer) y Oscar Santiago (AI Specialist).
- **Contacto** con correo, WhatsApp, ubicación en Monterrey, Nuevo León y formulario conectado a FormSubmit.
- **Navegación por anclas** hacia `#projects` y `#contact`.
- **SEO y metadatos**: title, description, keywords, canonical, Open Graph, Twitter Cards, JSON-LD de `Organization` y `WebSite`.
- **PWA y rastreo**: `manifest.json`, `robots.txt`, `sitemap.xml` y redirecciones canónicas con `.htaccess`.
- **Accesibilidad**: enlace “Saltar al contenido principal”, `aria-label` en secciones y estilos `sr-only` con foco visible.

## Stack

- [Astro](https://docs.astro.build/) `7.1.3` con salida estática.
- [Tailwind CSS](https://tailwindcss.com/) `4.3.3` mediante `@tailwindcss/vite`.
- [Lucide Icons](https://lucide.dev/) (`@lucide/astro`) en el hero.
- [Font Awesome](https://fontawesome.com/) vía kit externo para tarjetas, equipo, contacto y footer.
- [FormSubmit](https://formsubmit.co/) como servicio del formulario de contacto.

## Estructura del proyecto

```text
DeltaHBC/
├── public/
│   ├── Images/
│   │   ├── Hero.webp
│   │   ├── CesarOliva.webp
│   │   ├── AndreAnzures.webp
│   │   ├── OscarSantiago.webp
│   │   └── Projects/
│   │       ├── Regionerate.webp
│   │       ├── Easytalk.webp
│   │       ├── IEEPCNL.webp
│   │       └── Skillpath.webp
│   ├── .htaccess
│   ├── manifest.json
│   ├── robots.txt
│   └── sitemap.xml
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── Hero.astro
│   │   ├── About.astro
│   │   ├── Projects.astro
│   │   ├── Team.astro
│   │   ├── Contact.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   └── index.astro
│   └── styles/
│       └── global.css
├── astro.config.mjs
├── package.json
├── tsconfig.json
└── docs/readme/          # Banner e imágenes usadas en este README
```

## Requisitos

- **Node.js 22.12 o superior**.
- **npm** (incluido con Node.js).

## Instalación y uso

1. Clona el repositorio y entra al proyecto:

```bash
git clone https://github.com/deltahbc2/DeltaHBC.git
cd DeltaHBC
```

2. Instala las dependencias:

```bash
npm install
```

3. Inicia el servidor de desarrollo:

```bash
npm run dev
```

El sitio estará disponible en `http://localhost:4321`.

## Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia Astro en modo desarrollo. |
| `npm run build` | Genera el sitio estático en `dist/`. |
| `npm run preview` | Sirve localmente la build de `dist/`. |
| `npm run astro` | Ejecuta la CLI de Astro. |

## Build y despliegue

```bash
npm run build
npm run preview
```

La build se genera en `dist/` y puede publicarse en cualquier hosting estático. El proyecto está configurado para `https://deltahbc.com` en `astro.config.mjs`.

- `public/.htaccess` redirige a HTTPS y elimina el prefijo `www` en servidores Apache.
- `public/robots.txt` y `public/sitemap.xml` apuntan a `https://deltahbc.com`.
- El formulario de contacto envía a FormSubmit; si cambia el correo de destino, actualiza el `action` en `src/components/Contact.astro`.
- `public/sitemap.xml` se mantiene de forma manual; si agregas páginas nuevas, recuerda actualizarlo.
- El detalle de las optimizaciones SEO implementadas está en [`SEO_IMPROVEMENTS.md`](SEO_IMPROVEMENTS.md).

## Equipo

- **César Oliva** — Frontend Developer · [LinkedIn](https://www.linkedin.com/in/olivavc/) · [Portafolio](https://bycesaroliva.com)
- **André Anzures** — Backend Developer
- **Oscar Santiago** — AI Specialist

## Contacto

- Correo: [contacto@deltahbc.com](mailto:contacto@deltahbc.com)
- WhatsApp: [+52 81 4799 0195](https://wa.me/528147990195)
- Ubicación: Monterrey, Nuevo León
