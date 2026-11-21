# Rappi · Operación en MiTienda

| Tarea | Punto de entrada | Último resultado documentado |
|---|---|---|
| Actualizar stock | [Guía de actualización](actualizar-stock/README.md) | Excel de Lima y Provincia validados localmente. Cada región conserva 16 filas pendientes de cruce. |
| Subir productos | [Guía de alta masiva](subir-productos/README.md) | Plantilla vigente de 67 fichas para las seis tiendas, seleccionadas por stock total, saldo físico en tienda o inclusión solicitada. |

**Qué tarea abrir.** Para cambiar disponibilidad y unidades de productos que ya existen en una tienda, abrir Actualizar stock. Para crear una ficha nueva en el catálogo, abrir Subir productos. El alcance confirmado del alta es una ficha por SKU para asociar a las seis tiendas. La regularización de disponibilidad y unidades se hace después con una exportación actualizada de MiTienda.

**Términos de los archivos.** En `Productos personalizados`, `Cantidad` es el número de unidades incluidas en la presentación comercial. En la exportación `Productos` de MiTienda, `Unidades disponibles` es el cupo vendible de ese SKU en esa tienda. Los Excel de control conservan la evidencia de cálculo y revisión.

**Último corte documentado.** Noviembre de 2026. Los archivos que figuran en los historiales corresponden a ese corte. Para una nueva ejecución, usar inventario y exportaciones vigentes y volver a comprobar las cabeceras y las sucursales.
