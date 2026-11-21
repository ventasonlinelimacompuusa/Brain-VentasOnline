# Actualizar stock · Lima

Aplicar el [procedimiento común](README.md) con la exportación de Lima y el inventario de Lima. Los nombres del corte documentado fueron `ProductosActualizacion-es (6).xlsx`, hoja `Productos`, y `STOCK2026.xls`, hoja `STOCK ALMACENES`.

| Tienda | Nombre de MiTienda | ID | Saldo de `STOCK ALMACENES` |
|---|---|---:|---|
| Plaza Norte | `COMPUUSA PLAZA NORTE` | 59517 | `PLAZA NORTE` (`O`) |
| Plaza Lima Sur | `Compuusa Plaza Lima Sur` | 66284 | `P. LIMA SUR` (`N`) |
| Mall del Sur | `Compuusa San Juan de Miraflores` | 15083 | `MALL DEL SUR` (`M`) + `LIMA` (`L`) |

El inventario usa `CODIGO` en `B`. La equivalencia entre San Juan de Miraflores y Mall del Sur fue confirmada durante la ejecución. Para Mall del Sur, sumar los dos saldos del mismo SKU aunque uno de ellos sea cero. Aplicar los umbrales al total.

| Mall del Sur | Lima | Total | Resultado en MiTienda |
|---:|---:|---:|---|
| 1 | 1 | 2 | `NO`, 0 |
| 3 | 0 | 3 | `SI`, 1 |
| 0 | 3 | 3 | `SI`, 1 |
| 2 | 2 | 4 | `SI`, 1 |
| 2 | 3 | 5 | `SI`, 2 |
| 4 | 1 | 5 | `SI`, 2 |

Si falta alguno de los dos saldos o es inválido, registrar la fila para revisión y conservar sus valores. Los resultados del corte están en el [historial](historial.md#lima--17-de-noviembre-de-2026).
