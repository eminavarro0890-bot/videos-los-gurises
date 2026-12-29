# videos-los-gurises

De acá el dueño ve los videos de cada mes y, en los que se publicitaron, los resultados del anuncio.

**Página para el cliente:** https://eminavarro0890-bot.github.io/videos-los-gurises/

## Qué hay en esta carpeta
- `index.html`: la página que ve el cliente.
- `img/`: el logo y la foto del local de la portada.
- `2026-12/`: los videos (`.mp4`) y sus portadas (`.jpg`) de diciembre 2026. Cada mes tiene su carpeta.
- `.nojekyll`: un aviso para que GitHub muestre la página tal cual está.

## Cómo sumar un mes nuevo
1. Crear una carpeta con el año y el mes, por ejemplo `2027-01`.
2. Subir ahí cada video y su portada con el mismo nombre (`promo.mp4` y `promo.jpg`).
3. En `index.html`, agregar el mes arriba de todo en la lista `MESES`.

## Cómo sumar los resultados de un anuncio
En `index.html`, dentro del video que se publicitó, agregar `anuncio:{...}` con sus números (copiar el de "Del mundo a Los Gurises" y cambiar los datos). Al video le aparece el botón "Ver resultados del anuncio".
