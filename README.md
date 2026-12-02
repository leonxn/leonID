# leonID

Tarjeta de presentación digital y CV web de **Carlos Roberto León Velásquez** — Ingeniero de Sistemas, Líder de Proyectos TI y Arquitecto de Software (Chiclayo, Perú).

## Qué incluye

- Perfil, experiencia (con logros desplegables), stack, proyectos de alto impacto, formación, certificaciones y reconocimientos.
- Contacto directo: WhatsApp, llamada, email, LinkedIn y GitHub.
- **Guardar contacto** (descarga vCard `.vcf`), **compartir** (Web Share API o copiar enlace) y **código QR** de la tarjeta.
- Navegación por secciones fija, SEO (Open Graph + JSON-LD `Person`), estilos de impresión y soporte de `prefers-reduced-motion`.

## Estructura

```
index.html        Página única (HTML + CSS + JS)
assets/avatar.jpg Foto de perfil (también usada como og:image)
```

Sin build ni dependencias locales: fuentes (Google Fonts), íconos (Font Awesome), animaciones (GSAP) y QR (qrcodejs) se cargan desde CDN.

## Ver en local

Abre `index.html` en el navegador, o sirve la carpeta:

```bash
npx serve .
```

## Publicar

Pensado para GitHub Pages (`Settings → Pages → Deploy from branch → main / root`). La URL esperada es `https://leonxn.github.io/leonID/`; si usas otro dominio, actualiza `og:url`, `og:image` y el JSON-LD en `index.html`.
