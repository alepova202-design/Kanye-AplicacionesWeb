# YE — Página de fans de Kanye West

Sitio web estático de varias páginas sobre la historia, la música y el impacto cultural de Kanye West.
Proyecto final de la materia **Aplicaciones Web** (julio 2026), hecho con **HTML y CSS**, sin frameworks.

**Ver en línea:** https://alepova202-design.github.io/Kanye-AplicacionesWeb/

## Páginas

| Página | Archivo | Qué tiene |
|---|---|---|
| Portada | `pro1.html` | Presentación del artista y acceso a las demás secciones |
| Historia y legado | `inicio.html` | Su historia, de Chicago al mundo |
| Discografía | `discografia.html` | Sus álbumes, cada uno con enlace a Spotify |
| Impacto cultural | `moda.html` | Su influencia en la moda y la cultura |

`index.html` solo redirige a `inicio.html`.

## Qué se usó

- **HTML5** con un menú de navegación común en todas las páginas.
- **Una sola hoja de estilos** (`estproyecto.css`, ~830 líneas):
  - acomodo con **Flexbox** y **CSS Grid**;
  - **diseño responsivo** con media queries, para que se vea bien en celular y en computadora;
  - texto que cambia de tamaño con la pantalla (`clamp()`);
  - menú fijo al hacer scroll (`position: sticky`) y transiciones.
- Publicado con **GitHub Pages**.

## Verlo en tu computadora

Descarga el repositorio y abre `index.html` en el navegador. No necesita instalar nada.

## Aviso

Proyecto escolar sin fines de lucro. Las fotos, portadas de álbumes y marcas pertenecen a sus respectivos dueños.
