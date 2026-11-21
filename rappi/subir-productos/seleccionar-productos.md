# Seleccionar productos y revisar duplicados

## Fuentes y cruce

1. Abrir un corte de stock consolidado. En noviembre de 2026 se usó `STOCKGENERAL21-11-2026.xls`, hoja `STOCK ALMACENES`, con 4.127 códigos únicos. Leer `CODIGO`, `PRODUCTO`, `PRECIO`, `PROMO` y los saldos equivalentes a las seis tiendas. Verificar que `CODIGO` sea único y conservar la fila de origen en el control.
2. Buscar cada SKU exacto en exportaciones vigentes de `Productos` de Lima y Provincia. En las exportaciones quitar las repeticiones iniciales de `compuusape_` solo para el cruce. Usar SKU y sucursal para saber dónde existe. Usar el nombre como alerta de posible duplicado y cotejar código, modelo y variante antes de decidir.
3. Consultar exportaciones históricas y el reporte de revisión física cuando estén disponibles. Un SKU en una exportación anterior requiere confirmar su estado actual. Una observación de producto resellado, abierto, casi nuevo o con condición dudosa requiere revisar la unidad física. Mantener este control incluso cuando el inventario indique saldo.
4. Si un SKU ya existe en alguna sucursal, revisar cómo asociar su ficha existente a las demás. Comparar también contra las filas efectivas del piloto y de la última plantilla de alta. Un código similar o un nombre parecido requiere revisar la variante. Por ejemplo, `UB500CAT5B` (V2) y `UB500CAT5B3` (V3) identifican productos distintos.
5. Cuando una familia apta queda sin categoría en el filtro, revisar el desplegable manualmente y registrar el mapeo encontrado. En noviembre se recuperaron así cuatro asistentes Amazon Alexa y un presentador Ugreen. Las categorías elegidas están en la [guía de fichas](completar-fichas.md).

## Surtido acordado

Priorizar memorias RAM, SSD internos y externos, discos externos compactos y accesorios comerciales livianos, como cables, adaptadores o lectores de tarjetas. Evaluar también otras familias aptas con una categoría válida. Las RAM están permitidas. En la clasificación de noviembre quedaron para revisión hasta confirmar su categoría en la plantilla.

| Motivo de exclusión | Ejemplos acordados |
|---|---|
| Tamaño, peso o valor | Laptops, impresoras, consolas PlayStation, celulares de alto valor y otros equipos voluminosos o costosos. El filtro del lote también apartó equipos como monitores, televisores, servidores y UPS. |
| Fuera del surtido | Funkos, juguetes, videojuegos de Nintendo o PS4, alcohol, Lamiglass, pizarras, PopSockets, ventiladores y trípodes. |
| Exclusiones incorporadas en la corrección | Cases, estuches, fundas, micas, protectores, vidrios y láminas de hidrogel. Excluir también el SKU `RTZTMF937`, `ROUTER ZTE OLO MF937 BLANCO + CHIP OLO (CLARO)`. |
| Garantía y repuestos | Piezas, repuestos, baterías de repuesto HP o iPhone, artículos identificados como garantía y audífonos Lenovo, Lenovo Kids, Awei o Cartoon. |
| Identificación | SKU exclusivamente numéricos. Si el código tiene caracteres dudosos, revisar el formato admitido por la plantilla. |

Evaluar el tipo de producto y la variante. Aplicar también las exclusiones a nombres alternativos, como láminas de protección e hidrogel. Si hay dudas sobre peso, valor, condición o categoría, dejar el SKU en revisión. Los umbrales generales de peso y precio para exclusión comercial quedaron por definir.

## Cómo se usó el stock en noviembre

Para formar la lista inicial se calculó la disponibilidad por tienda con los [umbrales de actualización de stock](../actualizar-stock/README.md#calcular-disponibilidad-y-unidades) y se apartaron los códigos sin unidades vendibles en las seis tiendas. Los saldos de Mall del Sur y Arequipa se calcularon con las reglas regionales, incluida la condición de `TIENDA MA.`.

La instrucción final cambió el criterio de alta. Los SKU elegidos se preparan para las seis tiendas y se pueden evaluar con stock en otros almacenes. Usar el saldo consolidado para identificar productos y registrar dónde están las unidades. Aplicar los umbrales por sucursal después del alta, al regularizar disponibilidad. El detalle de 13 asignaciones del piloto corresponde a la validación del planteamiento inicial. La [revisión posterior de candidatos](revisar-candidatos.md) documenta cómo se aplicó el criterio al mismo inventario.
