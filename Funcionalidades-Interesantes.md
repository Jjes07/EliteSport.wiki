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

La funcionalidad de descarga de órdenes en PDF permite a los usuarios obtener una factura digital de una orden específica de forma rápida y sencilla. Por ejemplo, cuando un usuario accede al detalle de una orden, puede hacer clic en un botón de descarga y el sistema generará automáticamente un archivo PDF con toda la información relevante de la compra, como los productos adquiridos, cantidades, precios y datos generales de la orden. Para esto se implementó una ruta protegida por autenticación que recibe el ID de la orden, un método en el controlador que obtiene la información correspondiente y genera el PDF a partir de una vista diseñada específicamente para este propósito, la cual estructura y presenta los datos de manera clara en el documento descargable.  
* Archivo: Controllers/OrderController.php  
* Método asociado: `downloadInvoice()`  
* Línea: (según ubicación en tu archivo) 