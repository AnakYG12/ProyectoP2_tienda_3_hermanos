# Tienda 3 Hermanos · Proyecto Unidad 2

Sitio web de la Tienda 3 Hermanos (La Modelo, Santo Domingo) con CSS externo y enfoque Mobile First.

## Estructura de estilos

| Archivo | Contenido | Responsable |
|---|---|---|
| css/recursos.css | Fuentes e iconos | Main |
| css/base.css | Variables, reset, tipografía, botones, formularios | Main |
| css/layout.css | Encabezado, menú y pie de página | Main |
| css/inicio.css | Portada (hero) | Main |
| css/productos.css | Tarjetas de producto | Rama Karen |
| css/catalogo.css | Filtros y orden del catálogo | Rama Karen |
| css/paginas.css | Páginas informativas (.story, galería) | Rama Karen |
| css/pedido.css | Pedido y cálculo del total | Rama Angelinen |
| css/extras.css | Ajustes por página (contacto, ubicación, galería, pedido) | Rama Angelinen |

## Páginas

- Main: index.html
- Rama feature/karen: catalogo.html, promociones.html, nosotros.html, horarios.html
- Rama feature/angelinen: pedido.html, contacto.html, ubicacion.html, multimedia.html

## Flujo de ramas

`main` recibe las tres partes mediante Pull Request. Ramas: `feature/karen` y `feature/angelinen`.
Cada parte modifica solo sus archivos.
