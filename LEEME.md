# Catálogo de módulos de FLIGHTSIMJET

Esta carpeta es el catálogo de módulos y novedades que lee el juego (pestaña MÓDULOS) y que se ve en
https://fcruzp.github.io/flightsimjet-catalogo/

- `catalogo.json`: la lista de módulos (`modules`) y las novedades (`news`). Al cambiar algo, sube la fecha `updated`.
  - `type`: `incluido` (viene con el juego), `oficial` (de FLIGHTSIMJET, aparte) o `comunidad`.
  - `status`: `disponible` o `proximamente`.
  - `image`: una foto 16:9 (960×540) en `img/`, sacada del propio juego.
  - `link`: dónde conseguirlo (la tienda de Steam, el Workshop o una página); opcional.
- `index.html`: la página web que enseña el mismo catálogo.

Para publicar: `.\tools\publicar_catalogo.ps1 "qué cambió"` (sube esta carpeta al repositorio público
`fcruzp/flightsimjet-catalogo`). El juego trae además una copia (`game/data/catalog/`) por si no hay internet:
cópiala ahí antes de generar una versión del juego.
