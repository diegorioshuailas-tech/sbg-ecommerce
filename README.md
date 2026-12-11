# SBG · Tienda online con el probador Cauce (prototipo)

Prototipo académico del Laboratorio de Ideación de Nuevos Productos y Servicios · Grupo 2 · Posgrado en Gestión Estratégica de Marketing Digital y Negocios por Internet, FCE-UBA.

Ecommerce inventado para **SBG** con la identidad de sbg.com.ar (logo, negro + naranja #F26827, Poppins) y el **probador virtual Cauce** integrado. No es el sitio oficial de SBG: productos y precios son de ejemplo y no se procesan pagos.

## Qué incluye
- **Home** al estilo SBG: hero antes/después, Pisos y Revestimientos por familia, destacados, nuevas colecciones, Sanitarios y Griferías, Showroom.
- **Catálogo** de 55 productos: Cementos, Maderas, Mármoles, Piedras, Metalizados, Cerámicos, Griferías, Sanitarios, Muebles de baño, Deco y ambientación (living, iluminación, plantas, comedor), Pinturas (látex y esmalte para puertas) y Adhesivos y pastinas. Menú desplegable, listados con filtros, fichas con calculadora de cajas y visor 3D.
- **Probador Cauce**: 14 ambientes listos para probar.
  - 6 fotos reales de ambientes vacíos (paredes blancas), calibradas a mano.
  - 5 ambientes 3D blancos (baño, cocina, living, dormitorio y baño vertical) con calibración exacta: el probador aplica cada pieza sin errores de perspectiva.
  - 4 baños y cocinas para reformar.
  - También se puede subir una foto propia.
  - Calcula m², cajas con 10% de desperdicio, latas de pintura y **sugiere pastina y adhesivo** según los m².
- **Ambientación como en Encaja**: además de los revestimientos, el probador suma muebles, plantas y lámparas en 3D y con foto real, en escala real. Las lámparas se encienden y hay un control de luz del día a noche (2700, 3000 o 4000 K). También se pueden pintar a mano paredes (látex) y puertas (esmalte), marcando las esquinas o con relleno automático. El sello de medidas avisa si algo no entra o se superpone.
- **Carga de productos con foto real** (#admin): quita el fondo en el navegador y publica el producto en el catálogo y el probador. Sólo funciona cuando la página se abre como artefacto de Claude con permiso de edición.
- **Carrito y checkout** (sin pagos reales), con revisión por un asesor.
- **Landings**: Showroom Experience, Quiénes somos, Cómo funciona Cauce (con el kernel de reglas de la IA), Ayuda (envíos, pagos, post venta) y Contacto.

## Cómo publicarla en GitHub Pages
1. Subí **todo el contenido de esta carpeta** (incluida `img`) al repositorio.
2. En *Settings → Pages*, elegí *Deploy from a branch*, rama `main`, carpeta `/ (root)`.
3. En un par de minutos queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`.

Para abrirla sin servidor (doble clic), usá `SBG-Cauce-prototipo-standalone.html`, que trae todas las imágenes adentro.

El asistente con Claude sólo responde cuando la página se abre como artefacto de Claude; en GitHub Pages el probador usa el análisis automático del navegador y los ambientes calibrados. Revestir, mover productos, calcular cajas y el carrito funcionan igual.

## Créditos
Fotos de [Unsplash](https://unsplash.com) (licencia libre). Ambientes 3D, texturas de travertino, pizarra, caliza, corten y zinc, griferías, sanitarios y muebles: generados para el prototipo.
