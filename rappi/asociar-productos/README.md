# Preparar la asociación de productos por tienda

Usar `ProductosAsociacion` cuando corresponda configurar precio, descuento, disponibilidad y unidades por sucursal de fichas que ya existen en MiTienda. Para comprobar qué fichas quedaron creadas o ya registradas después de una carga, revisar primero el [reporte de alta](../subir-productos/revisar-reporte-de-alta.md).

## Preparar el cruce

1. Guardar una copia de la exportación de asociación y abrir el inventario más reciente. Registrar los nombres de ambos archivos, la fecha de corte y las tiendas incluidas. En el corte del 23/11 se usaron `ProductosAsociacion-es23-11-2026.xlsx` y `STOCK-23-11-2026.xls`, hoja `STOCK ALMACENES`.
2. En la segunda hoja `Productos`, los datos del formato probado comienzan en la fila 6. Verificar `C` ID de tienda, `D` nombre de tienda, `E` ID del producto, `G` SKU y `H` nombre. Mantener una fila por asociación del archivo de origen y trabajar también las filas ocultas o filtradas. Desde el 10/12/2026, incluir `COMPUUSA RAYMONDI` cuando figure en la exportación y calcular su stock con `PRINCIPAL`. La exclusión de Raymondi correspondió al corte del 23/11/2026.
3. Leer el SKU como texto y quitar las repeticiones iniciales de `compuusape_` solo para comparar. Buscar primero el código exacto en `CODIGO`, conservando letras, separadores y ceros iniciales. Revisar espacios en los extremos y registrar cualquier ajuste. Si hace falta una [equivalencia confirmada](historial.md#equivalencias-y-desactivaciones), usar el código de destino para buscar tanto precio como stock y registrar el cruce. Comprobar que una equivalencia histórica siga correspondiendo al modelo del inventario vigente. El [corte del 30/11](../actualizar-stock/corte-30-11-2026.md) corrigió `SMPLS108G` a su coincidencia exacta e incorporó CAB244W, ADRMLG35H y MK120. Mantener el SKU original en `G`. Verificar coincidencias ambiguas o duplicadas antes de calcular.

## Completar precio y descuento

| Columna de `Productos` | Qué registrar |
|---|---|
| `K` · Precio | `PROMO` positiva como base. Con `PROMO` vacía o igual a cero, usar `PRECIO` positivo. Sumar un recargo y redondear a dos decimales. |
| `L` · Descuento | `0` numérico en todas las filas incluidas. |
| `M` · Disponibilidad | `SI` o `NO`, según la regla por tienda o la desactivación confirmada. |
| `N` · Unidades disponibles | `0`, `1` o `2`, según el saldo aplicable. |

Aplicar la [tabla de recargos](../subir-productos/calcular-precios.md) sobre la base. Sumar S/ 50 a un disco externo o a una base desde S/ 100. Sumar S/ 5 a un artículo pequeño con base de S/ 20. En el resto de bases menores a S/ 100, sumar S/ 10. Por ejemplo, el pad Teros `PDM3019SN` parte de S/ 20 y queda en S/ 25. Si el código falta o el precio de origen es inválido, conservar el valor previo de `K`, incluso si está vacío, y marcar `Precio pendiente` en el control. La promoción se refleja en la base de `K` y el descuento se registra en `L`.

## Calcular disponibilidad y unidades por sucursal

| Tienda en MiTienda | Columna o cálculo en `STOCK ALMACENES` |
|---|---|
| `COMPUUSA PLAZA NORTE` | `PLAZA NORTE` |
| `Compuusa Plaza Lima Sur` | `P. LIMA SUR` |
| `Compuusa San Juan de Miraflores` | `MALL DEL SUR` + `LIMA`. Sumar aunque una de las dos cantidades sea cero. |
| `Compuusa Arequipa`, Mall Arequipa | `TIENDA MA.` de forma independiente, desde el 10/12/2026. |
| `COMPUUSA RAYMONDI` | `PRINCIPAL` de forma independiente, desde el 10/12/2026. |
| `COMPUUSA CERRO COLORADO` | `T. CERRO` |
| `Compuusa Cusco` | `RP. CUSCO` |

Verificar que cada saldo requerido sea un entero mayor o igual a cero. Aplicar `NO` y 0 para 0 a 2 unidades, `SI` y 1 para 3 a 4, y `SI` y 2 desde 5. Mall Arequipa y Raymondi aplican esos umbrales a su propia columna. Consultar los [ejemplos vigentes de Provincia](../actualizar-stock/provincia.md). Estas son las reglas de disponibilidad por asociación. El [filtro físico para elegir fichas de alta](../subir-productos/validar-stock-para-alta.md) se aplica en la etapa de catálogo.

Para un SKU numérico sin equivalencia confirmada, aplicar `NO` y 0. Si tiene equivalencia confirmada, usar el saldo del código de destino. Para los SKU expresamente desactivados, aplicar `NO` y 0 y dejar pendiente el precio cuando falta en el inventario. Una ausencia sin instrucción de desactivación o un saldo inválido requiere revisión. Registrar los valores originales y resolver cualquier `SI` sin unidades antes de enviar el archivo.

## Comprobar y entregar

1. Guardar la plantilla corregida y el control con nombres de fecha y versión. Comprobar que la copia mantenga hojas, IDs, SKU, formatos y desplegables. Para el corte documentado se recalcularon `K:N` en las filas atendidas y se ajustaron los rangos tras retirar Raymondi.
2. Reabrir ambos archivos y recalcular por fila desde el inventario original. Comprobar la base, el recargo, el descuento cero, la equivalencia, los saldos compartidos, el resultado `M:N` y las celdas conservadas. Verificar que cada `SI` tenga 1 o 2 unidades y cada `NO` tenga 0 en las filas resueltas.
3. En `Control`, guardar fila de origen, tienda, SKU original, código comparado, fila de inventario, decisión de precio y saldo e incidencia. En `Pendientes`, registrar el precio conservado, disponibilidad, unidades y motivo. Conciliar los totales por tienda con la hoja `Productos`.
4. Después de importar en MiTienda, guardar el resultado y comprobar precio, disponibilidad y unidades por SKU y sucursal. Registrar cualquier fila rechazada antes de reintentar.

El [historial de asociación](historial.md) identifica los Excel correctos del 23/11/2026 y las excepciones aplicadas.
