# Actualizar stock de productos existentes

- [Lima](lima.md) — Plaza Norte, Plaza Lima Sur y Mall del Sur.
- [Provincia](provincia.md) — Mall Arequipa, Raymondi, Cerro Colorado y Cusco. Regla independiente vigente desde el 10/12/2026.
- [Historial, archivos e incidencias](historial.md) — resultados de las ejecuciones de noviembre de 2026.

Para una exportación `ProductosAsociacion` que requiere precio y descuento además de disponibilidad y unidades, seguir la [guía de asociación por tienda](../asociar-productos/README.md).

Cuando el usuario solicita recalcular también precio y descuento en una plantilla de actualización, aplicar esas mismas reglas a `K:L` y las reglas por sede a `M:N`. El [corte del 30/11/2026](corte-30-11-2026.md) documenta esa ejecución y sus equivalencias vigentes.

## Preparar el cruce

1. Reunir una exportación vigente de MiTienda y el inventario de la región. Guardar una copia de trabajo de la exportación. Registrar la fecha del corte y confirmar que ambas fuentes corresponden a las sucursales que se van a actualizar.
2. Revisar la segunda hoja `Productos`. En los formatos validados, los datos empiezan en la fila 6. `C` es el ID de tienda, `D` el nombre de tienda, `E` el ID de producto, `G` el SKU, `H` el nombre de producto, `M` la disponibilidad y `N` las unidades disponibles. Considerar también las filas ocultas o filtradas.
3. Indexar el inventario por `CODIGO` y detectar duplicados antes de cruzar. Un duplicado ambiguo impide decidir qué saldo corresponde. En las ejecuciones originales el cálculo se detenía si el inventario contenía códigos duplicados.
4. Para comparar, quitar el prefijo inicial `compuusape_`, incluidas sus repeticiones consecutivas. La detección del prefijo admite variaciones de mayúsculas. Comparar el código restante de forma exacta y como texto, respetando las letras, separadores y ceros iniciales. Conservar el SKU original de MiTienda en el Excel. Buscar primero el código exacto vigente antes de recurrir a una equivalencia histórica. Comprobar los espacios iniciales o finales y registrar cualquier ajuste utilizado para el cruce. Una normalización que produzca códigos duplicados requiere revisión. El 30/11, `ADRMLG35H` coincidió con un código de origen que tenía un espacio final.
5. Si el código resultante contiene exclusivamente dígitos y carece de equivalencia confirmada, asignar `NO` y `0`. Con equivalencia confirmada, usar el código de destino para precio y stock. Por ejemplo, `798302161443` corresponde a `CADEPOXT12` y `97855088802` a `KTLOGMK120`. Para los demás códigos, exigir una coincidencia exacta y una tienda identificada. Registrar como pendiente un SKU vacío o ilegible, un código ausente, una tienda no confirmada o un saldo inválido.

Una desactivación por ausencia de inventario corresponde al corte revisado. Volver a calcular cuando el producto aparezca en un inventario posterior con saldo válido. El usuario autorizó desactivar los productos que conservaron precio pendiente al cierre del 30/11, conservando el precio anterior. Registrar esa decisión en el control.

## Calcular disponibilidad y unidades

Usar la fórmula de la tienda descrita en [Lima](lima.md) o [Provincia](provincia.md). Cada componente requerido debe ser un entero mayor o igual a cero. Un saldo vacío, con texto, decimal o negativo requiere revisión.

| Saldo válido de la tienda o total aplicable | Disponibilidad (`M`) | Unidades disponibles (`N`) |
|---:|---|---:|
| 0 a 2 | `NO` | 0 |
| 3 a 4 | `SI` | 1 |
| 5 o más | `SI` | 2 |

Desde el 10/12/2026, Mall Arequipa utiliza únicamente `TIENDA MA.` y Raymondi utiliza únicamente `PRINCIPAL`. Aplicar los umbrales a cada saldo por separado. La suma condicionada de ambas columnas corresponde a los cortes históricos de noviembre.

## Guardar y validar

1. Escribir únicamente en `M` y `N` de las filas verificadas de la copia. En los casos pendientes conservar ambas celdas con sus valores originales. Guardar el resultado como un Excel nuevo.
2. Volver a abrir el resultado y recalcular cada fila desde el inventario original. Comprobar las transiciones en 2, 3, 4 y 5 unidades, los casos de saldo compartido, los códigos numéricos y el tratamiento de las incidencias.
3. Comparar contra la exportación original. Verificar hojas, filas, SKU, tiendas, precios, filtros, validaciones y formato. En la ejecución documentada se comprobó que los cambios del archivo final estuvieran limitados a las celdas de disponibilidad y unidades previstas.
4. Entregar el Excel y un resumen por tienda de `SI/1`, `SI/2`, `NO/0` y pendientes. Distinguir filas procesadas, verificadas y efectivamente cambiadas. Separar en el resumen las desactivaciones por stock de las desactivaciones por SKU numérico.
5. En el reporte de incidencias registrar fila de `Productos`, tienda, ID de producto, SKU original, código comparado, nombre, motivo, disponibilidad y unidades conservadas. Identificar cuáles continúan habilitadas con saldo pendiente.
6. Si se realiza la importación en MiTienda, registrar la fecha y el resultado del portal. Cotejar el cambio por SKU y tienda con una exportación posterior y guardar el detalle de las filas rechazadas.
