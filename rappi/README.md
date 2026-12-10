# Rappi · Operación en MiTienda

| Tarea | Punto de entrada | Último resultado documentado |
|---|---|---|
| Actualizar stock | [Guía de actualización](actualizar-stock/README.md) | Corte del 30/11 con 2.811 filas de disponibilidad y unidades verificadas, 2.751 precios validados y 60 precios pendientes con productos desactivados. [Registro del corte](actualizar-stock/corte-30-11-2026.md). |
| Subir productos | [Guía de alta masiva](subir-productos/README.md) | El 23/11 Rappi creó 22 fichas, identificó 24 ya registradas y dejó dos pendientes por imágenes. |
| Asociar productos | [Guía de asociación por tienda](asociar-productos/README.md) | Copia corregida con 612 filas de disponibilidad validada, 591 precios verificados y 21 pendientes. |

**Qué tarea abrir.** Para crear una ficha de catálogo, usar Subir productos. Para configurar precio, descuento, disponibilidad y unidades por sucursal con `ProductosAsociacion`, usar Asociar productos. Para ajustes de disponibilidad de productos existentes con `ProductosActualizacion`, usar Actualizar stock.

**Términos de los archivos.** En `Productos personalizados`, `Cantidad` es el número de unidades incluidas en la presentación comercial. En la exportación `Productos` de MiTienda, `Unidades disponibles` es el cupo vendible de ese SKU en esa tienda. Los Excel de control conservan la evidencia de cálculo y revisión.

**Último corte documentado.** Noviembre de 2026. Los archivos que figuran en los historiales corresponden a ese corte. Para una nueva ejecución, usar inventario y exportaciones vigentes y volver a comprobar las cabeceras y las sucursales.

**Regla vigente desde el 10/12/2026.** Mall Arequipa utiliza `TIENDA MA.` y Raymondi utiliza `PRINCIPAL`. Cada tienda aplica los umbrales de forma independiente. La [guía de Provincia](actualizar-stock/provincia.md) contiene las equivalencias y ejemplos para actualización y asociación.
