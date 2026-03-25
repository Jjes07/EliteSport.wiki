## Funcionalidad 1: Búsqueda por nombre
La funcionalidad de búsqueda por nombre permite a los usuarios realizar la busqueda  de productos de manera más rápida. Esto es posible solamente digitando el nombre del producto que esta buscando en la barra de texto.
* Archivo: Models/Product.php
* Método asociado: searchByNameAndCategory()
* Linea: 151

## Funcionalidad 2: Búsqueda por categoría
La funcionalidad de búsqueda por categoría permite a los usuarios realizar la busqueda de productos de manera más rápida. Esto es posible desplegando un menú de opciones el cual tiene las categorias de los productos, por último el usuario selecciona una opción y realiza la búsqueda.
* Archivo: Models/Product.php
* Método asociado: searchByNameAndCategory()
* Linea: 151

## Funcionalidad 3: Filtrado de Reviews

La funcionalidad de filtrado de reseñas permite a los usuarios visualizar únicamente las opiniones de un producto según la calificación que les interese. Por ejemplo, si alguien quiere ver solo las reseñas de 5 estrellas o combinar las de 4 y 5 estrellas, puede seleccionar esas opciones en un panel lateral y el sistema mostrará automáticamente las opiniones que coincidan con su selección. Para esto se implementaron checkboxes que actualizan la URL con los filtros elegidos, y el sistema responde mostrando solo las reseñas que cumplen con esos criterios.
* Archivo: Models/Review.php
* Métodos asociados: `processFilters()` & `getReviewsWithFilters()`

## Funcionalidad 4: Descarga de órdenes en PDF

Esta funcionalidad permite a los usuarios descargar una factura en PDF de una orden específica. Desde el detalle de la orden, el usuario hace clic en un botón y el sistema genera automáticamente un PDF con los productos, cantidades, precios y datos de la orden. Se implementó una ruta protegida, un método en el controlador que obtiene los datos y una vista que estructura el PDF.  
* Archivo: Controllers/OrderController.php & Models/Order.php   
* Método asociado: `downloadInvoice()` & `generateInvoicePdf()`  
* Línea: 80 & 169  