# Actualizar stock · Provincia

Aplicar el [procedimiento común](README.md) con la exportación de Provincia y el inventario de Provincia. Los nombres del corte documentado fueron `ProductosActualizacion-PROVINCIA.xlsx`, hoja `Productos`, y `STOCK2026-PROVINCIA.xls`, hoja `STOCK ALMACENES`.

| Tienda | Nombre de MiTienda | ID | Saldo de `STOCK ALMACENES` |
|---|---|---:|---|
| Arequipa | `Compuusa Arequipa` | 15082 | `PRINCIPAL` (`F`) + `TIENDA MA.` (`G`), condicionado a `TIENDA MA.` |
| Cerro Colorado | `COMPUUSA CERRO COLORADO` | 60055 | `T. CERRO` (`H`) |
| Cusco | `Compuusa Cusco` | 66254 | `RP. CUSCO` (`I`) |

El inventario usa `CODIGO` en `B`. Cerro Colorado y Cusco usan su saldo individual. En Arequipa, validar ambos saldos y comprobar primero `TIENDA MA.`. Si es cero, registrar `NO` y `0`. Si tiene al menos una unidad, sumar con `PRINCIPAL` y aplicar los umbrales al total. `PRINCIPAL` es el almacén y su saldo puede variar, por eso se exige presencia en tienda.

| Principal | Tienda MA. | Total | Resultado en MiTienda |
|---:|---:|---:|---|
| 3 | 0 | 3 | `NO`, 0 |
| 10 | 0 | 10 | `NO`, 0 |
| 0 | 1 | 1 | `NO`, 0 |
| 2 | 1 | 3 | `SI`, 1 |
| 0 | 3 | 3 | `SI`, 1 |
| 3 | 1 | 4 | `SI`, 1 |
| 4 | 1 | 5 | `SI`, 2 |

Durante la validación, comprobar todos los SKU de Arequipa con `TIENDA MA.` igual a cero. Los resultados del corte están en el [historial](historial.md#provincia--18-de-noviembre-de-2026).
