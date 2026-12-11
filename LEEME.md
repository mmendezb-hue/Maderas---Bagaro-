# Sitio web Forestal Bagaro

- `index.html`: sitio completo (HTML + JS). Ábrelo directamente en el navegador.
- `css/tailwind.css`: Tailwind compilado (no depende de CDN).
- `img/`: fotos reales de la empresa optimizadas para web.

Para recompilar el CSS tras cambiar clases en index.html:

    npx tailwindcss@3.4.17 -c tailwind.config.js -o css/tailwind.css --minify

El formulario de cotización hoy prepara la solicitud (copiar / abrir en correo).
Para producción, conectar el envío a un backend o servicio de formularios.

Sitio publicado: https://maderas-bagaro.netlify.app (deploy automático desde la rama main).
