# Revisar el resultado de una carga de productos

Después de cargar `Productos personalizados`, guardar el archivo `-SUMMARY...csv` que devuelve Rappi junto con la plantilla enviada. Abrir el CSV con `sku` y `ean` como texto. Comparar el conjunto de SKU con la plantilla y revisar cualquier ausencia, duplicado o código inesperado.

| Campo del CSV | Para qué se usa |
|---|---|
| `sku` | Identificar la ficha exacta y cruzarla con la plantilla enviada. |
| `status_code` y `description` | Clasificar el resultado y leer el motivo devuelto por Rappi. |
| `retailer_product_id` | Guardar el ID de la ficha cuando el reporte lo informa. Para una ficha existente, buscar su ID en MiTienda o en la exportación de asociación si falta en el CSV. |
| `assigned_category` | Comprobar la categoría que asignó Rappi frente a la categoría solicitada. |
| `ean` | Revisar el código enviado cuando corresponda. El formato del corte documentado permitía dejarlo vacío. |

| Estado devuelto en el corte del 23/11/2026 | Acción |
|---|---|
| `created` · Producto creado | Guardar el ID y comprobar la categoría asignada. Incluir la ficha en el cruce de asociación por tienda. |
| `product_already_exists` · Producto ya registrado | Usar la ficha existente. Buscar el SKU y sus asociaciones en MiTienda antes de preparar una nueva carga. |
| `missing_images` · Sin imágenes asociadas | Revisar la foto de la variante, asociarla y reintentar esos SKU. Conservar el motivo hasta recibir el nuevo resultado. |

En el CSV del 23/11, la falta de imagen aparece con `status_code` igual a `null|missing_images`. Si aparecen otros estados, guardar el código y el mensaje exactos y resolver la incidencia antes de reintentar. Cruzar los SKU creados y ya registrados con el archivo de asociación. Verificar cada par SKU y sucursal requerido. La presencia del código en ese Excel acredita una fila de asociación disponible para procesar. El resultado de la importación y la disponibilidad efectiva se comprueban después en el portal.

El [resultado del corte del 23/11/2026](historial.md#resultado-de-la-carga-en-rappi) contiene los recuentos y los SKU con observaciones. Para preparar `Precio`, `Descuento`, `Disponibilidad` y `Unidades disponibles` por tienda, seguir la [guía de asociación](../asociar-productos/README.md).
