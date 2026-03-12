README – Aplicación web xx_disWeb26
==================================

1. Instrucciones para ejecutar la página
----------------------------------------

1. La carpeta principal del proyecto debe llamarse: `xx_disWeb26`.
   Dentro de ella se encuentran al menos estos elementos:

   - `pagina.html`        → Página principal de la aplicación web
   - `alumnos.html`       → Página con la información de los integrantes
   - Carpeta `Imagenes`   → Imágenes usadas en el sitio (logo UIS, cuento, arcoíris, fotografía, etc.)
   - Carpeta `Audios`     → Archivos de audio (en este caso solo se referencian, no es obligatorio llevarlos)
   - Carpeta `css`        → (Opcional si se decide separar los estilos en un archivo `.css`)
   - `README`             → Este archivo de instrucciones

2. Para ejecutar la aplicación:

   - Abrir un navegador web moderno (Chrome, Edge, Firefox).
   - Ir al menú “Archivo → Abrir archivo” o arrastrar el archivo
     `pagina.html` al navegador.
   - La página cargará mostrando por defecto el carrusel de animales,
     el menú lateral y la barra superior con las opciones
     “Formulario HTML5”, “Wikipedia” y “una fotografía”.

3. Navegación principal:

   - Menú lateral:
     - **Inicio**: muestra el carrusel de animales domésticos.
     - **Cuento**: muestra el cuento “El guardián de la biblioteca infinita”
       con primera letra y primera línea estilizadas.
     - **Arcoíris**: muestra una sección con título y texto con efecto de
       arcoíris sobre un fondo degradado multicolor.
     - **Mosaico multimedia**: muestra videos de YouTube y audios
       organizados en un mosaico.

   - Barra superior:
     - **Formulario HTML5**: carga un cuestionario general con distintos
       tipos de controles HTML5.
     - **Wikipedia**: muestra la portada de Wikipedia dentro de la página
       mediante un iframe.
     - **Una fotografía**: muestra una fotografía centrada y con borde.

   - Pie de página:
     - En el footer aparece el texto “Los alumnos”. Al hacer clic abre
       la página `alumnos.html` con la información de los integrantes
       del grupo y un botón para regresar al inicio/cerrar.

4. Requisitos técnicos para que funcione correctamente:

   - Mantener la misma estructura de carpetas (especialmente `Imagenes`
     y `Audios`) para que las rutas de las imágenes y los audios no se rompan.
   - Conexión a Internet recomendada, ya que:
     - Se usa CDN de Bootstrap.
     - Los videos de la sección “Mosaico multimedia” son enlaces a YouTube.
     - La sección “Wikipedia” carga el sitio oficial mediante iframe.
   - El archivo `pagina.html` debe permanecer en la raíz de `xx_disWeb26`
     para que los enlaces relativos funcionen sin modificaciones.


2. Particularidades de diseño y cómo se cumplen las especificaciones
--------------------------------------------------------------------

1. **Metodologías de maquetación (Grid, Flex, Bootstrap)**

   - Se utiliza **Bootstrap 5** como metodología principal para el diseño
     responsivo y la estructura general (sistema de “container”, “row”,
     “col-*”, cards, botones, etc.).
   - Se usan **clases Flex** y **propiedades flexbox** para alinear
     vertical y horizontalmente algunos contenedores (por ejemplo,
     elementos del cuento, tarjetas del mosaico, fotografía centrada).
   - El mosaico multimedia de videos y música está organizado con el
     sistema de columnas de Bootstrap (grid de 3 columnas en escritorio).
   - El título de la página en `<title>` indica que se trata de una
     página parcial construida principalmente con Bootstrap.

2. **Carrusel de animales (requisito 2)**

   - Al iniciar la aplicación se muestra un carrusel (`carousel` de
     Bootstrap) con 4 animales domésticos (perro, gato, conejo y hámster).
   - El carrusel está configurado para reproducirse de manera continua
     (ciclo infinito) y permite avanzar y retroceder manualmente.

3. **Barra de menú con tooltip (requisito 3)**

   - En la barra superior se ubican los elementos “Formulario HTML5”,
     “Wikipedia” y “una fotografía”.
   - Cada opción puede asociarse a un `title` (tooltip del navegador) o
     a un `data-bs-toggle="tooltip"` de Bootstrap para mostrar una breve
     descripción al pasar el cursor.

4. **Mosaico de audios y videos con grid (requisito 4 y obligatorio)**

   - La sección “Mosaico multimedia” se divide en:
     - **Videos**: 3 tarjetas, cada una con miniatura (thumbnail) de
       YouTube y un botón que abre el video en una pestaña nueva.
     - **Música**: 3 columnas (Vallenato, Popular, Merengue) con dos
       controles `<audio>` en cada columna.
   - Todos los videos y audios son **enlaces a la web** (YouTube y rutas
     de audio). No se insertan archivos de gran tamaño dentro de la
     página, cumpliendo el requisito de peso ligero.

5. **Cuento con primera letra y primera línea diferentes (requisito 6)**

   - En la sección “Cuento” se aplican pseudoelementos CSS:
     - `p::first-line` para cambiar estilo de la primera línea.
     - `p::first-letter` para agrandar y resaltar la primera letra
       de cada párrafo.
   - Esto genera un efecto de texto estilizado similar a libros antiguos.

6. **Arcoíris de letras con fuente especial (requisito 7)**

   - El título “Arco iris” se compone de letras coloreadas individualmente
     y el texto descriptivo se muestra con:
     - Fuente especial importada desde **Google Fonts**
       (por ejemplo, `Dancing Script`).
     - Degradado de color aplicado al texto mediante
       `background-clip: text` y `text-fill-color: transparent`
       para simular un efecto arcoíris.
   - El fondo de la sección también utiliza un degradado multicolor suave.

7. **Favicon relacionado con aula de clase (requisito 8)**

   - En el `<head>` de la página principal se debe incluir una línea como:
     `<link rel="icon" type="image/png" href="Imagenes/favicon_clase.png">`
   - Ese ícono representa un aula de clase y se muestra en la pestaña
     del navegador (barra de direcciones).

8. **Footer con integrantes usando grid (requisito 5)**

   - La página `alumnos.html` muestra la información de los integrantes
     del grupo usando el sistema de grid de Bootstrap:
       - Dos filas y cuatro columnas (en resoluciones grandes),
         cada celda con el nombre y código del estudiante.
   - En viewport menores de 576px podría añadirse una regla media query
     para:
       - Cambiar tamaño de letra a `0.5rem`.
       - Cambiar el color de fondo del grid para diferenciar la versión
         móvil.

9. **Responsiveness / Diseño responsive (requisito 10)**

   - Se usa el grid de Bootstrap para que las columnas se apilen
     automáticamente cuando el ancho de pantalla es menor a 576px.
   - Se pueden definir reglas `@media (max-width: 576px)` para:
     - Cambiar color de fondo general.
     - Reducir el tamaño de la tipografía, por ejemplo a `0.8rem` en
       el contenido y `0.5rem` en la parte de integrantes.
   - El menú lateral, el contenido principal y el mosaico se adaptan a
     pantallas pequeñas apilando los bloques verticalmente.

10. **Organización de archivos (requisito 10, sección d)**

   - La aplicación está organizada según se solicita:
     - Carpeta raíz: `xx_disWeb26`.
     - Carpeta `css/` (opcionalmente `estilos.css` si se extraen los
       estilos del `<style>` interno).
     - Carpeta `Imagenes/` para logos, fotos, ilustraciones del cuento
       y favicon.
     - Carpeta `Audios/` para los archivos de música de referencia.
     - Archivo `pagina.html` como punto de entrada.
     - Archivo `alumnos.html` para la información del grupo.
     - Archivo `README` con estas instrucciones.

11. **Otras características de diseño**

   - Menú lateral con botones estilizados (bordes, hover y desplazamiento
     suave hacia la derecha).
   - Sección “Fotografía” con imagen centrada, borde negro y esquinas
     redondeadas.
   - Botón en `alumnos.html` para “Cerrar y regresar al inicio”,
     que permite volver a la página principal.

Fin del README.
