# Operación de Ripley en Compuusa

## Inventario y surtido

- Usar el último corte físico de STOCK GENERAL y sumar únicamente Lima y Mall del Sur por SKU ERP exacto. El stock total de Productos Web sirve como referencia, no como saldo por sede. Registrar compromisos conocidos.
- Replicar el cupo Rappi usado en el corte. De 0 a 2 unidades físicas corresponde cupo 0, de 3 a 4 corresponde 1 y desde 5 corresponde 2. Verificar el parámetro vigente antes de cargar.
- Aplicar las exclusiones explícitas de Rappi y Ripley y registrar el motivo por SKU. Ejecutar bajas comerciales autorizadas con cantidad 0 y verificar que la oferta quede inactiva. En el corte se conservaron laptops, monitores e impresoras que solo estaban fuera del surtido de Rappi.

## Identidad y ficha

- Cruzar SKU ERP, SKU de oferta, PMP, EAN y número de parte. Confirmar color, capacidad, longitud y revisión. Buscar en el catálogo propio y público para evitar duplicados. Un PMP público es candidato hasta confirmar asociación en Seller Center.
- Copiar nombre y descripción desde el ERP. Usar la plantilla XLSX de la categoría exacta. En el piloto, los CSV fallaron con categorías acentuadas y el XLSX permitió integrar las fichas.
- Cargar todas las fotos del ERP a RGallery en una carpeta por SKU y usar las URLs que devuelve la galería. Verificar peso y dimensiones del empaque. Si el MPN y la variante física discrepan, cotejar la etiqueta antes de publicar.

## Oferta y control

- Crear la oferta con SKU ERP, condición Nuevo, cupo verificado, alerta 1 y clase logística mínima aplicable. Dejar vacías las condiciones de pedido cuando no correspondan.
- Usar el precio final calculado con el parámetro vigente de Rappi. El recargo observado en el piloto fue S/ 10. Registrar promoción si existe un precio regular verificable. En los dos cables aprobados se aplicó precio único y disponibilidad del 05/12/2026 al 05/12/2030.
- Guardar el ID de importación y verificar ficha publicada, precio y stock por SKU. El historial puede mostrar En curso cuando Catalog Manager ya muestra la ficha como publicada.
- Conciliar antes y después, mantener el checklist al día y verificar el corte antes de reutilizar un archivo histórico.

## Manual detallado

Consulta el [manual operativo de Ripley](Manual_operativo_Ripley_11-12-2026.md) para rutas, procedimientos, ejemplos, incidencias y pendientes al 11/12/2026.
