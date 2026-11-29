# Argentino de Mataderos — propuesta de sitio

Sitio estático de una sola página, adaptable a celulares y listo para publicarse con **GitHub Pages**. No requiere compilación, Node, backend ni servicios propios: GitHub Pages sirve `index.html` y las imágenes directamente.

## Contenido

- `index.html`: la página completa, con estilos incluidos.
- `assets/cancha.jpg`: imagen local usada en la portada y la galería.
- `assets/escudo.jpg`: imagen local usada como escudo/identificador visual.
- `.nojekyll`: evita el procesamiento de Jekyll y deja que GitHub Pages sirva los archivos tal cual.

**Crédito del proyecto:** diseño y desarrollo, Lorenzo Giamborino · `lorenzogiamborino@gmail.com` · Instagram [@lologiambo](https://www.instagram.com/lologiambo/).

## Verlo en tu computadora

Abrí `index.html` en un navegador. También podés iniciar un servidor local desde esta carpeta con:

```sh
python3 -m http.server 8000
```

Luego visitá `http://localhost:8000`.

## Publicarlo con GitHub Pages

1. Creá un repositorio nuevo en GitHub.
2. Descomprimí el proyecto y subí **el contenido** de esta carpeta a la raíz del repositorio. `index.html` debe quedar al mismo nivel que `README.md` y `assets/`.
3. En el repositorio, abrí **Settings → Pages**.
4. En **Build and deployment**, elegí **Deploy from a branch**, seleccioná la rama `main` y la carpeta `/ (root)`; guardá los cambios.
5. Esperá a que termine la publicación. GitHub mostrará el enlace del sitio en la misma sección de Pages.

Si el repositorio es de usuario/organización, se publica en el dominio habitual de GitHub Pages; si es un repositorio de proyecto, GitHub Pages añade el nombre del repositorio al camino. Las rutas de las imágenes son relativas (`assets/...`), así que funcionan en ambos casos.

## Actualizar datos y enlaces

Editá `index.html`. Los enlaces actuales de redes son externos:

- Facebook: https://www.facebook.com/argentinodemataderos/
- Instagram de fútbol infantil mencionado en la propuesta: https://www.instagram.com/categoria2016/
- Instagram personal de crédito: https://www.instagram.com/lologiambo/

La dirección, el teléfono y la información de contacto se muestran en el HTML; verificá que sigan vigentes antes de publicar.

## Nota sobre fotos, escudo e información

La propuesta no es el sitio oficial ni implica aprobación del Club Social y Deportivo Argentino de Mataderos. Las imágenes incluidas se obtuvieron de fuentes públicas para la maqueta. Antes de difundir públicamente el sitio, confirmá que tenés autorización para reutilizar el escudo y las fotografías. La dirección y el teléfono se contrastaron con la ficha pública de MataderosBarrial: https://www.mataderosbarrial.com.ar/clubes.php.

No se incluye fixture en vivo, inscripción de socios, pagos, formulario conectado ni panel administrativo.
