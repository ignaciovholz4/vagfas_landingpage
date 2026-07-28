# vagfas_landingpage

Landing page de **VAGFAS** — Insumos para el Agro (fertilizantes, biológicos y tratamientos de semilla).

Sitio estático en HTML/CSS/JS. No requiere build ni dependencias: se sube tal cual al hosting.

## Estructura

- `index.html` — home (incluye el video de fondo del hero)
- `about.html`, `services.html`, `blog.html`, `blog-details.html`, `testimonials.html`, `contact.html`
- `assets/` — css, js, img, vendor y video
- `forms/` — script PHP del formulario de contacto

## Video del hero

El hero elige el video según el ancho de pantalla (ver el script al final de `index.html`):

- Mobile (≤ 767px): `assets/video/verticalbanner.mp4`
- Desktop: `assets/video/horizontalbanner.mp4`

Los nombres son case-sensitive en el servidor, respetar minúsculas al subir.

## Deploy

Subir el contenido de esta carpeta a `public_html/` en Hostinger (vía File Manager o FTP).

## Desarrollo local

Abrir `index.html` en el navegador, o levantar un servidor estático:

```bash
python -m http.server 8000
```
