# Web de Teresa Avendaño: prueba con editor (Pages CMS)

Prueba de la nueva estructura. La web original no se ha tocado.

- **Editar contenido:** https://app.pagescms.org → abrir este repositorio.
- **Estructura:** Categoría › Grupo (opcional) › Proyecto.
  - Un grupo con 1 proyecto: la tarjeta lleva directamente al proyecto.
  - Un grupo con 2 o más: muestra su propia lista de tarjetas.
- **Contenido:** `src/contenido/` (un archivo `.md` por proyecto, grupo o categoría).
- **Diseño:** `src/_includes/` (plantillas) y `src/css/`.
- **Publicación:** cada cambio en `main` reconstruye y publica la web en GitHub Pages (`.github/workflows/deploy.yml`).

Para verla en local: `npm install` y luego `npm run dev`.
