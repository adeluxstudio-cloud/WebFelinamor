# Felinamor

Landing page de **Felinamor** — criadero felino premium en Medellín, Antioquia.

Sitio estático (HTML + CSS + JS, sin paso de build).

## Estructura

- `index.html` — página principal
- `felinamor.css` — estilos
- `felinamor.js` — interacciones / animaciones (GSAP)
- `public/assets/` — imágenes y recursos

## Desarrollo local

Cualquier servidor estático sirve. Por ejemplo:

```bash
npx serve .
# o
python -m http.server 3000
```

## Despliegue

Desplegado en Vercel como sitio estático. La configuración está en `vercel.json`.
Para producción basta con conectar este repositorio en [vercel.com](https://vercel.com)
e importarlo — no requiere comandos de build.
