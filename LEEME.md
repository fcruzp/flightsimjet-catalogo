# Catálogo de módulos de FLIGHTSIMJET

Esta carpeta es el catálogo de módulos y novedades que lee el juego (pestaña MÓDULOS) y que se ve en
https://fcruzp.github.io/flightsimjet-catalogo/

- `catalogo.json`: la lista de módulos (`modules`) y las novedades (`news`). Al cambiar algo, sube la fecha `updated`.
  - `type`: `incluido` (viene con el juego), `oficial` (de FLIGHTSIMJET, aparte) o `comunidad`.
  - `status`: `disponible` o `proximamente`.
  - `link`: dónde conseguirlo (el Workshop o una página); opcional.
  - `steam_url`: su página en la tienda de Steam; sale la etiqueta **STEAM** y el botón VER EN STEAM.
  - `new`: `true` para que salga **NUEVO** aunque todavía no esté listo (un módulo en preparación). Sin él, sale NUEVO durante 14 días desde su `date`.
  - `image`: una foto 16:9 de 1600×900 en `img/`, sacada del propio juego.
- `index.html`: la página web que enseña el mismo catálogo.

Para publicar: `.\tools\publicar_catalogo.ps1 "qué cambió"` (sube esta carpeta al repositorio público
`fcruzp/flightsimjet-catalogo`). El juego trae además una copia (`game/data/catalog/`) por si no hay internet:
cópiala ahí antes de generar una versión del juego.
