# BTS Fansite

Mi primer acercamiento al desarrollo frontend: una web temática sobre BTS.

El objetivo fue aprender a estructurar una web con varias páginas, aplicar estilos con CSS e incorporar imágenes, formularios y componentes visuales.

## Contenido

- **Inicio:** presentación del grupo.
- **Integrantes:** fotografías y fichas individuales con información de los miembros.
- **Discografía:** carrusel de portadas e información musical.
- **Tour:** página informativa con un formulario de suscripción.
- **Contacto:** diseño de un formulario de contacto.

La web incluye navegación entre páginas, enlaces a redes sociales, cursores personalizados y efectos visuales al interactuar con los elementos.

## Tecnologías

- **HTML5:** estructura de las páginas, navegación, tablas y formularios.
- **CSS3:** estilos, tipografías, fondos, transiciones y ventanas emergentes.
- **Flexbox y media queries:** distribución de elementos y ajustes para pantallas pequeñas.
- **Bootstrap 3 y jQuery:** carrusel de imágenes.
- **Font Awesome:** iconos.
- **Google Fonts:** tipografías Luckiest Guy y Roboto Slab.

Las bibliotecas externas se cargan mediante CDN.

## Qué aprendí

- Organizar una web en varias páginas enlazadas.
- Separar el contenido HTML de los estilos CSS.
- Trabajar con selectores, clases y posicionamiento.
- Distribuir elementos con Flexbox.
- Aplicar efectos `hover`, transiciones y cursores personalizados.
- Mostrar fichas emergentes mediante selectores CSS y el estado de los inputs.
- Crear formularios con campos obligatorios.
- Incorporar componentes de bibliotecas externas.
- Añadir ajustes de diseño mediante media queries.

## Organización del proyecto

| Archivo o carpeta | Contenido |
| --- | --- |
| `index.html` | Página principal. |
| `miembros.html` | Información de los integrantes. |
| `discografia.html` | Discografía y carrusel de álbumes. |
| `tour.html` | Información del tour y formulario de suscripción. |
| `contacto.html` | Formulario de contacto. |
| `sistemas.html` | Página adicional con un formulario externo incrustado. |
| `styles.css` | Estilos compartidos. |
| `ALBUMS/` | Portadas de los álbumes. |
| `MIEMBROS/` | Fotografías de los integrantes. |
| `FOTOS/` | Fondos, logotipos e imágenes generales. |
| `CURSORES/` | Imágenes de los cursores personalizados. |

## Cómo visualizarla

1. Descarga o clona el repositorio.
2. Abre `index.html` en el navegador.
3. Utiliza el menú para navegar por las distintas páginas.

También puedes abrir la carpeta en Visual Studio Code y utilizar Live Server.

Se necesita conexión a internet para cargar las fuentes, los iconos y las bibliotecas externas.

## Alcance del proyecto

Es una web estática centrada en la maquetación y el aprendizaje de HTML y CSS.

Los formularios de contacto y suscripción son una práctica de interfaz: el proyecto no incluye un backend que procese sus envíos.

