# Calcular el precio de venta

1. Usar `PROMO` cuando sea un importe numérico válido y positivo. Con `PROMO` vacía o igual a cero, usar `PRECIO`. Si la promoción informada es inválida o el precio base no es un importe positivo, dejar el SKU para revisión.
2. Elegir un solo recargo y sumarlo al precio base. Aplicar primero el tramo específico que corresponda al tipo de producto. El control debe mostrar precio regular, promoción, precio base, origen de la base, recargo y precio Rappi en soles.

| Tramo acordado | Rango del plan | Importe utilizado al preparar la ampliación |
|---|---:|---:|
| Artículo pequeño cuya base es S/ 20 | S/ 5 a S/ 8 | S/ 5 |
| Otros productos con base inferior a S/ 100 | S/ 10 | S/ 10 |
| Disco externo u otro producto elegible de mayor valor | S/ 50 a S/ 100 | S/ 50. El lote usó este importe para discos externos o bases de S/ 100 o más que entraron en la plantilla. |

Ejemplos del corte, incluidos casos de la primera ampliación

| SKU | Base | Recargo | Precio de control |
|---|---:|---:|---:|
| `MKGDT64NM` | S/ 39 de promoción | S/ 10 | S/ 49 |
| `ADBSTPCV8` | S/ 10 de promoción sobre S/ 20 regular | S/ 10 | S/ 20 |
| `DSEBWPD2N` | S/ 799 de precio regular | S/ 50 | S/ 849 |

Después de la corrección de surtido, quedaron 22 fichas con recargo de S/ 10 y 24 con recargo de S/ 50. El tramo de S/ 5 sigue documentado como parte del parámetro acordado.

En la auditoría ERP se añadieron cuatro Alexa con recargo de S/ 50 y el presentador Ugreen con recargo de S/ 10. El control pasó a 23 recargos de S/ 10 y 28 de S/ 50. Por ejemplo, el Echo Dot gris `ASISALX5TO` tomó S/ 249 de promoción como base y quedó en S/ 299 en el control. El presentador `UGR50654` tomó un precio regular de S/ 59 y quedó en S/ 69.

La instrucción final para este lote fue aplicar el parámetro de recargos y dejar para después el cálculo de comisión. Los valores S/ 5 y S/ 50 fueron los mínimos elegidos dentro de sus rangos. El control inicial del piloto contemplaba un cálculo con comisión para recargos variables y quedó como referencia de esa etapa. Si se retoma, validar la condición comercial de Compuusa en su acuerdo o liquidación. Rappi Retail Perú remite el cargo a la cláusula tercera del acuerdo comercial. [Términos de Rappi Retail Perú, sección 15](https://legal.rappi.com/peru/terminos-y-condiciones-vertical-retail-peru/)
