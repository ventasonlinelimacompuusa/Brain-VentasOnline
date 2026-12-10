# Actualizar stock · Provincia

Regla vigente desde el **10/12/2026**, confirmada por el usuario. Aplicar el [procedimiento común](README.md) al inventario y la exportación vigentes.

| Tienda | Nombre documentado en MiTienda | ID conocido | Columna de stock |
|---|---|---:|---|
| Mall Arequipa | `Compuusa Arequipa` | 15082 | `TIENDA MA.` |
| Raymondi | `COMPUUSA RAYMONDI` | Comprobar en la exportación vigente | `PRINCIPAL` |
| Cerro Colorado | `COMPUUSA CERRO COLORADO` | 60055 | `T. CERRO` |
| Cusco | `Compuusa Cusco` | 66254 | `RP. CUSCO` |

Mall Arequipa y Raymondi utilizan su columna de forma independiente. Buscar los saldos por encabezado, porque las posiciones cambian entre archivos. Verificar el nombre y el ID de cada tienda en la exportación vigente antes de escribir resultados. Raymondi utiliza `PRINCIPAL` conforme a la nueva instrucción del usuario.

Cada saldo debe ser un entero mayor o igual que cero. Aplicar los umbrales a la columna correspondiente a cada tienda.

| Stock de la sede | Disponibilidad | Unidades disponibles |
|---:|---|---:|
| 0 a 2 | `NO` | 0 |
| 3 a 4 | `SI` | 1 |
| 5 o más | `SI` | 2 |

## Ejemplos vigentes

| PRINCIPAL | TIENDA MA. | Mall Arequipa | Raymondi |
|---:|---:|---|---|
| 10 | 0 | `NO`, 0 | `SI`, 2 |
| 2 | 1 | `NO`, 0 | `NO`, 0 |
| 4 | 3 | `SI`, 1 | `SI`, 1 |
| 0 | 5 | `SI`, 2 | `NO`, 0 |
| 5 | 2 | `NO`, 0 | `SI`, 2 |

Comprobar por SKU y tienda el saldo de origen, el resultado esperado y las celdas guardadas. Un saldo ausente o inválido requiere revisión, con su motivo en el control.

## Referencia histórica

Hasta el corte del 30/11/2026 se aplicaba a Arequipa la suma de `PRINCIPAL` y `TIENDA MA.`, condicionada a presencia en `TIENDA MA.`. Esa regla corresponde a los resultados históricos de noviembre. Las siguientes actualizaciones y asociaciones aplicarán la regla independiente del 10/12/2026. La exclusión de Raymondi en la asociación del 23/11 también corresponde a aquel corte.

Consultar el [historial de ejecuciones](historial.md) para las versiones anteriores. Este cambio documenta las reglas para próximas ejecuciones. La actualización de archivos y la importación de un nuevo corte se registrarán cuando se realicen.
