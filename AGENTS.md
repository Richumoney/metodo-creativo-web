# Página web de Método Creativo (Patricia Pinto)

Página simple en HTML y CSS, sin dependencias ni compilación. Se publica en **Cloudflare Pages**, conectada a este repositorio: cada vez que se sube un cambio a `main`, la página se actualiza sola.

## Estructura
- `index.html`: inicio, guías, servicios, resultados, sobre mí y contacto.
- `guias/index.html`: biblioteca de guías gratis. Es el link que recibe la gente que comenta en Instagram o Facebook.
- `guias/*.pdf`: las guías.
- `assets/estilos.css`: todos los estilos.
- `assets/fonts/`: tipografías propias (Playfair Display, Poppins, Dancing Script, Caveat).
- `assets/img/`: fotos e imágenes.

## Reglas
- **Español neutro con tuteo.** Nunca voseo ("contame", "mirá", "querés"…).
- **Fondos claros siempre**, con los colores de la cuenta: durazno #FFF0E6, celeste #E8F9FC, lavanda #F0EEFF, crema #FFFAF5; naranja #FF6B35, cyan #00B8D4, morado #6C63FF; texto #1A1A2E.
- **Resultados:** nunca nombrar las cuentas propias de Patricia. Decir "una de mis cuentas" u "otra cuenta". Solo cifras que se vean en capturas reales.
- **Fotos:** solo las fotos de Patricia de `assets/img/`. La de inicio va sin fondo, como sticker. La de "Sobre mí" va con su fondo.
- **WhatsApp:** 5492617128330 (está en el script al final de `index.html`).

## Cómo agregar una guía nueva
1. Copiar el PDF en `guias/` con un nombre corto, sin espacios ni tildes (ej. `las-ia-que-uso.pdf`).
2. Hacer una imagen de portada (la primera página del PDF) en `assets/img/guia-<nombre>-portada.png`.
3. En `guias/index.html` y en la sección de guías de `index.html`, cambiar la tarjeta "Muy pronto" por una "Disponible", con portada, título, descripción y el botón "Descargar gratis" apuntando al PDF. El título tiene que ser **igual al del reel o carrusel** que la promociona.
4. Revisar en computadora y en celular, hacer commit y push a `main`.
