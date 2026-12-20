# Tu página gatuna

Web estática lista para GitHub Pages. Sin cookies, analítica ni rastreadores.

## Publicación
1. Descomprime este archivo.
2. Sube estos archivos sueltos a la raíz del repositorio (sin carpetas):
   `index.html`, `favicon.svg`, `robots.txt`, `sitemap.xml`,
   `fraunces-latin-wght-normal.woff2` y `plus-jakarta-sans-latin-wght-normal.woff2`.
3. En GitHub: Settings → Pages → Deploy from a branch → `main` / root.

## Contenido
- Secciones: llegada a casa, plantas peligrosas, alimentación, cuidados, tu mejor amigo y preparativos.
- Contacto: tupaginagatuna@outlook.com · Bluesky: https://bsky.app/profile/tupaginagatuna.es · Mastodon: https://mast.lat/@tupaginagatuna
- Aviso de privacidad y atribución a Retrovulcano.
- Selector claro/oscuro (recuerda la elección) y checklist con guardado local.

## Técnico
- Todo el CSS está unificado en un único bloque `<style>` en la cabecera, con la paleta definida una sola vez (variables `:root` para modo claro y `[data-theme=dark]` para el oscuro).
- Menú superior: siempre hay una opción marcada, la primera («Llegada a casa») por defecto; al pulsar una opción se ve igual que al desplazarte por la página.
- Paleta clara renovada (amarillo sol, turquesa, rosa y violeta sobre tintes vivos). Contraste revisado en modo claro y oscuro, en escritorio y móvil.
- Gato de la introducción redibujado con el mismo estilo que el resto de gatos (cabeza reutilizada de `#cat-orange`), grande y centrado sobre su círculo; en modo oscuro lleva un borde claro para que destaque.
- Fuentes alojadas en el propio sitio; respeta `prefers-reduced-motion`.
