# Atlas térmico de Zaragoza — versión independiente 3.0
Actualización del 26/12/2026. Atlas académico en español, preparado para GitHub Pages.

## Publicar o actualizar sin instalar programas

- Para mantener la dirección ya existente, abre https://github.com/191182e/atlas-zaragoza.
- Si prefieres conservar una copia pública diferente, crea un repositorio **Public**, por ejemplo `atlas-zaragoza-v3`. No es necesario borrar ni cambiar de visibilidad los anteriores.
- Para un respaldo privado, utiliza el repositorio `arbolado_urbano` existente (o un repositorio nuevo privado). Mantén fuera de los repositorios públicos archivos no autorizados, datos personales o credenciales.

### Repositorio público (GitHub Pages)

1. Descomprime este ZIP en el equipo.
2. En la raíz del repositorio (pestaña **Code**), pulsa **Add file → Upload files**. En un repositorio todavía vacío, pulsa **uploading an existing file**.
3. Desde el explorador de archivos arrastra la carpeta completa `docs` al área de carga. Debe conservarse la ruta `docs/index.html`, `docs/assets/atlas.js`, `docs/copernicus/...`. No arrastres el ZIP ni entres en la carpeta `docs` del repositorio antes de arrastrarla.
4. Escribe el mensaje de commit: `Atlas v3: visor GIS, importaciones y gráficos`. Elige confirmar en `main` si la rama lo permite y pulsa **Commit changes**. Si GitHub obliga a crear otra rama, abre y fusiona el pull request.
5. En **Settings → Pages**, verifica **Deploy from a branch → main → /docs → Save**. Si ya estaba configurado, no es necesario cambiar la configuración.
6. Comprueba **Actions** y abre la URL indicada por GitHub cuando termine la publicación. Para `atlas-zaragoza-v3`, la URL prevista es https://191182e.github.io/atlas-zaragoza-v3/.

En la versión pública únicamente hace falta cargar `docs`. La actualización sustituye archivos con el mismo nombre y añade los nuevos, sin borrar archivos ajenos. El paquete tiene menos de 100 archivos y ningún archivo supera el límite individual de 25 MiB de la carga web.

### Repositorio privado de respaldo

Desde la raíz del repositorio privado, carga en una única confirmación las carpetas `docs`, `src`, `scripts`, y los archivos `README.md`, `package.json`, `build.mjs`, `.gitignore`. No elimines el respaldo antiguo ni información propia. El ZIP no contiene los servicios privados de ChatGPT, sus cuentas, credenciales ni datos de los usuarios.

## Novedades de la versión 3

- Mapa de fondo OpenStreetMap activable, reproyectado para el visor ETRS89 / UTM 30N. Requiere conexión a internet; la atribución se mantiene visible.
- Mis capas de investigación: carga local de CSV o XLSX (primera hoja, máximo 256 columnas, coordenadas X/Y o lon/lat), GeoJSON en EPSG:4326 y GeoTIFF numérico norte-arriba de una banda en EPSG:25830. Selecciona el sistema de coordenadas correcto para tablas. Se conserva el cero como valor válido y se excluye NoData del análisis raster. Se muestran los elementos que intersectan el ámbito y se recorta únicamente el dibujo; no se modifican archivos originales.
- Límite de 20 MB por archivo, 50.000 elementos o 4 millones de píxeles por ráster, ocho capas locales por sesión. Para SHP/GPKG, exporta a GeoJSON WGS84 en QGIS/ArcGIS Pro. Para rásteres de otras proyecciones, reproyecta previamente con software GIS, preservando el significado de las variables.
- Control de opacidad, consulta de atributos y exportación PNG de capas sin fondo OSM. Exportación de gráficos a CSV/PNG. Cuatro gráficos de datos reales Copernicus; las capas propias muestran histogramas y estadísticas descriptivas. Los datos importados no se validan científicamente de forma automática. Los rásteres se analizan por centros de píxel dentro del rectángulo; las estadísticas vectoriales no ponderan por área.
- La demostración sintética se activa voluntariamente; no es un resultado ni una fuente del TFM.
- Los datos térmicos originales de UNIZAR siguen pendientes de autorización/entrega; no hay correlaciones térmicas reales. El visor original está vinculado y atribuido.
- Al importar una capa no se envía el archivo a internet. Las capas importadas se mantienen al navegar entre secciones, pero se pierden al recargar. Mi espacio local (IndexedDB) permite guardar archivos de trabajo en ese navegador; GitHub Pages no aporta cuentas, almacenamiento compartido ni servidor.

## Datos científicos

- TCD 2024, 10 m: 2.340.900 píxeles válidos (0 % se distingue de NoData).
- Urban Atlas 2021 ES005L2 V01_R01: 6.943 polígonos recortados.
- EPSG:25830, Xmin 668200, Xmax 683500, Ymin 4605300, Ymax 4620600; 234,09 km².
- 23.409 celdas geométricas de 100 m, provisional hasta conseguir los GeoTIFF térmicos de UNIZAR.
- Visor térmico original UNIZAR enlazado, con sus fuentes. No se incluyen los GeoTIFF de UNIZAR.
- Las fuentes, metadatos, manuales y validación se mantienen en el catálogo, con atribución a Copernicus CLMS / EEA, financiación de la Unión Europea y metodología de elaboración propia.

Los GeoTIFF, GeoPackage, CSV, XML, PDF, SLD y archivos web derivados están en `docs/copernicus/`. El código de procesamiento GIS está en `scripts/process-copernicus.py` (requiere Python, GDAL, NumPy y Pillow; recibe tres parámetros: carpeta de originales, carpeta de resultados científicos y carpeta de productos web). Los originales se conservan aparte.

## Edición y compilación

`src/Atlas.tsx` contiene la navegación, el visor original de UNIZAR, gráficos, importaciones y el espacio local; `src/copernicus.tsx` contiene el mapa y las nuevas referencias; `src/styles.css` contiene el diseño.

Con Node.js instalado, abre una terminal en la raíz y ejecuta:
```sh
npm install
npm run build
```
Esto recompila `docs/assets/atlas.js` y `docs/assets/atlas.css`. Los datos en `docs/copernicus` se conservan. Para probar en local, sirve `docs` con un servidor HTTP (no abriendo directamente index.html). Al subir solo `docs` a GitHub Pages, no hace falta ejecutar estos comandos.

## Límites de la versión gratuita estática

GitHub Pages no ejecuta el backend de ChatGPT Sites. `Mi espacio local` conserva su almacenamiento IndexedDB en el navegador; los archivos no se sincronizan entre diferentes dispositivos ni repositorios. No hay cuentas multiusuario ni espacio compartido en servidor. La versión hospedada en ChatGPT es independiente. Las capas Copernicus y sus descargas sí son autónomas y el visor térmico original sigue dependiendo de UNIZAR.

## Referencias

- https://doi.org/10.2909/e677441e-fb94-431c-b4f9-304f10e4dfd8
- https://doi.org/10.2909/05ae1ee1-e550-4e66-b74d-4926322d981a
- https://land.copernicus.eu/en/data-policy
- https://grupoclima.unizar.es/ICUzgz2026/
