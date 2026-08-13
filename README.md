# CryptoYogui — Website

Landing page de **CryptoYogui**, un método de inversión consciente que une la disciplina de la meditación con la disciplina del mercado.

Sitio en producción: **[cryptoyogui.com](https://cryptoyogui.com)**

---

## Estructura del proyecto

```
CryptoYogui/
├── index.html        # Página principal (HTML + CSS + JS, todo inline)
├── logo-icon.png      # Emblema (ícono) usado en header, footer y marcas de agua
├── favicon.png         # Ícono de la pestaña del navegador
└── og-image.png       # Imagen de vista previa social (Open Graph / Twitter Card)
```

## Stack técnico

- **HTML5** semántico, sin dependencias ni build step
- **CSS3**: custom properties, `clamp()`, grid, animaciones respetando `prefers-reduced-motion`
- **JavaScript vanilla**: sin frameworks
- **Google Fonts**: Fraunces (display) + Inter (texto) + JetBrains Mono (etiquetas)

## Secciones y funciones

- **Hero** con ritual de respiración animado (4-7-8) y velas reactivas
- **La práctica** — cuatro pilares del método
- **Índice de Calma del Mercado** — medidor interactivo (SVG + aguja), conceptual/ilustrativo
- **Filosofía** — cita fundacional + manifiesto
- **Preguntas frecuentes** — acordeón accesible
- **Empieza** — tres formas de comenzar (sesión gratis, portafolio consciente, comunidad)
- **Modal de práctica guiada** — respiración 4-7-8 con inicio/pausa y contador de ciclos
- Menú móvil, barra de progreso de scroll, animaciones de aparición al hacer scroll — todo con *progressive enhancement* (el sitio es 100% funcional sin JavaScript)

## Despliegue

El sitio se despliega como **Cloudflare Worker (activos estáticos)** en la cuenta de Cloudflare, enlazado al dominio `cryptoyogui.com` mediante un dominio personalizado. La carga de archivos se hace desde el dashboard de Cloudflare (Workers y Pages → `criptoyogui` → Nueva implementación).

## Aviso

CryptoYogui ofrece contenido educativo y una práctica de bienestar aplicada a las finanzas personales. No constituye asesoría financiera, gestión de activos ni recomendación de inversión.
