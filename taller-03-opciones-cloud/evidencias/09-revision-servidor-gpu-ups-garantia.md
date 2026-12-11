# Evidencia 08 — Revisión de servidor, GPU, UPS y garantía

**Taller 03 — Opciones Cloud**  
**Grupo:** G02  
**Fecha de consulta:** 10/12/2026  
**Estado:** cotización pública provisional; falta proforma formal del proveedor.

## 1. Requisito del taller

La alternativa de compra debe contemplar un servidor con al menos 16 núcleos físicos / 32 hilos, 128 GB de RAM y 1 TB SSD NVMe, además de una GPU de 24 GB, UPS, respaldo y garantía de cinco años. El precio debe registrarse sin IVA en la plantilla, con fuente y fecha.

## 2. Servidor Dell PowerEdge R670 — candidato provisional

### AJ STORE (Cuenca)

- **Producto:** Dell PowerEdge R670 1U.
- **SKU del proveedor:** AJ-03488.
- **Precio publicado:** USD 56.109,01 con IVA incluido.
- **Equivalente antes de IVA para la plantilla:** USD 48.790,44 (56.109,01 ÷ 1,15).
- **Configuración publicada:** doble Intel Xeon 6515P 16C; 8 × 32 GB RAM (256 GB); 2 × 960 GB + 3 × 3,84 TB.
- **Garantía indicada en el código del producto:** 3YB (tres años básicos).
- **Disponibilidad:** la ficha pide consultar stock y plazo de entrega.
- **Fuente:** https://store.ajstore.ec/tienda/producto/5295-servidor-dell-r670-1u-xeon-doble-6515p-16c-series-6p-8x32gb2x960gb-3x384tbh965i1gb-q

**Validación:** Intel confirma que cada Xeon 6515P tiene 16 núcleos y 32 hilos. Al ser una configuración doble, el título del producto implica 32 núcleos físicos y 64 hilos en total; también publica 256 GB de RAM. Es superior a los mínimos del taller y puede estar sobredimensionada para el caso.

La ficha del proveedor no especifica si los discos de 960 GB y 3,84 TB son NVMe. Por eso el servidor se registra como candidato y no como configuración aprobada. La plataforma R670 admite unidades NVMe, pero eso no demuestra que las unidades de esta oferta sean NVMe.

Fuentes técnicas:
- Intel Xeon 6515P: https://www.intel.com/content/www/us/en/products/sku/242669/intel-xeon-6515p-processor-72m-cache-2-30-ghz/specifications.html
- Dell PowerEdge R670 — hoja técnica: https://www.delltechnologies.com/asset/es-es/products/servers/technical-support/poweredge-r670-spec-sheet.pdf
- Dell PowerEdge R670 — guía técnica: https://www.delltechnologies.com/asset/en-us/products/servers/technical-support/poweredge-r670-technical-guide.pdf

## 3. Comparación de precio del mismo modelo en Guayaquil

RG TECH Solutions publica el mismo SKU **DELSERRACR670272-D6515P832** por **USD 51.980,27**, precio final bajo régimen RIMPE, sin recargo adicional de IVA, y lo marca en stock. Indica despacho desde Guayaquil a todo Ecuador y garantía oficial.

Fuente: https://www.rgtechsolutions.ec/producto/servidor-dell-r670-1u-xeon-doble-6515p-16c-series-6p-8x32gb-2x960gb-3x3-84tb-h965i-1gb-qp-bt-3yb-delserracr670272-d6515p832

**Nota tributaria:** no se mezcló este precio final RIMPE con el valor antes de IVA de AJ STORE en la celda de cálculo, porque la plantilla aplica 15 % de IVA a todas las alternativas. Se conserva como comparación y se debe pedir una proforma formal con el tratamiento tributario explícito.

## 4. GPU correcta para el PowerEdge R670

Se reemplaza la RTX 4090 anotada anteriormente por una **NVIDIA L4 de 24 GB y 72 W**.

Dell confirma que el PowerEdge R670 soporta hasta tres GPU NVIDIA L4 de ancho simple, 24 GB y 72 W. La RTX 4090 no debe asumirse compatible con este chasis: su consumo y formato no corresponden a la GPU validada para el R670.

- **Modelo requerido:** NVIDIA L4 Tensor Core, 24 GB, PCIe, single-width, pasiva, 72 W.
- **Precio local:** pendiente; no se encontró una cotización pública verificable de un proveedor ecuatoriano para esta tarjeta.
- **Fuente oficial Dell:** https://www.dell.com/support/manuals/es-pr/poweredge-r670/r670_ism_pub/especificaciones-de-la-gpu?guid=guid-f8cc9f81-3dad-4f5e-9c4d-e56d0bc42f3d&lang=es-mx

## 5. UPS actualizado

Se reemplaza el UPS anterior de 1500 VA / 900 W por una unidad online de mayor capacidad:

- **Proveedor:** Ecuacomp Ecuador.
- **Producto:** ENERGYPOWER EA903STD-63.
- **Especificación publicada:** 3000 VA / 2700 W, 120 V, doble conversión online, ocho tomas.
- **Precio publicado:** USD 554,99 sin IVA.
- **Disponibilidad:** listado como disponible.
- **Fuente:** https://ecuacomp.com/producto/ups-energypower-on-line-ea903std-63-de-3000va-3kva-2700w-8-tomas-con-lcd-120v/

El UPS debe dimensionarse definitivamente con el consumo real de la configuración final, la carga de los demás equipos conectados y la autonomía requerida.

## 6. Garantía de cinco años

La oferta del R670 muestra el código **3YB**, que apunta a tres años básicos. Orizontel, distribuidor autorizado Dell EMC en Ecuador, indica que los servidores PowerEdge pueden ampliar su cobertura a entre tres y cinco años mediante Dell ProSupport Plus, con opciones de soporte 24x7 y atención en sitio.

No se encontró un precio público para ampliar a cinco años esta configuración exacta. La celda de precio de garantía permanece vacía para no inventar un valor.

Fuente: https://orizontel.ec/dell-emc/

## 7. Estado de la hoja de cálculo

- Se registró el precio antes de IVA del servidor publicado por AJ STORE: **USD 48.790,44**.
- Se sustituyó la RTX 4090 por NVIDIA L4 y se dejó el precio pendiente.
- Se actualizó el UPS a **USD 554,99 antes de IVA**.
- Se mantuvo el respaldo externo de 2 TB previamente cotizado.
- La garantía a cinco años permanece pendiente.
- La hoja «3 TCO» se marcó como **límite inferior provisional**, porque todavía excluye el precio de la GPU L4 y la extensión de garantía, y falta confirmar que los discos del servidor sean NVMe.

Con los valores que sí están registrados (servidor, UPS y disco externo), el TCO de compra calculado es aproximadamente **USD 107.499,59 a tres años**, incluyendo el IVA y los gastos comunes definidos en la plantilla. Este importe no es definitivo: faltan la GPU, la garantía de cinco años y la confirmación de la configuración NVMe.

## 8. Solicitud de proforma para enviar al proveedor

> Buenas tardes. Somos estudiantes de Ingeniería en Sistemas de Información y estamos realizando una comparación técnica y económica para un proyecto académico.
>
> Necesitamos una proforma de un servidor Dell PowerEdge que cumpla como mínimo con:
>
> - Procesador: 16 núcleos físicos y 32 hilos como mínimo.
> - Memoria: 128 GB DDR5 ECC registrada.
> - Almacenamiento: mínimo 1 TB SSD NVMe (favor indicar modelo e interfaz exacta).
> - GPU: NVIDIA L4 de 24 GB, 72 W, validada por Dell para el chasis propuesto.
> - Fuentes de alimentación redundantes.
> - Garantía total de cinco años, preferiblemente Dell ProSupport Plus.
>
> Vimos publicado el Dell PowerEdge R670 con SKU AJ-03488 / DELSERRACR670272-D6515P832. ¿Podrían confirmar si los discos de esa configuración son NVMe, si es posible ajustar el equipo a los requisitos mínimos y cuánto cuesta incluir la NVIDIA L4 y la garantía de cinco años?
>
> Por favor, indiquen precio final, IVA o régimen tributario aplicable, disponibilidad, tiempo de entrega y cobertura exacta de la garantía. Muchas gracias.

## 9. Conclusión

El Dell PowerEdge R670 es técnicamente un candidato viable para el proyecto porque admite NVMe y la GPU NVIDIA L4 de 24 GB. Sin embargo, la oferta pública encontrada no confirma que sus discos sean NVMe, excede los mínimos de CPU y RAM, y solo identifica tres años básicos de garantía. Por tanto, la compra de equipos todavía no puede considerarse cerrada hasta recibir la proforma con NVMe, L4 y cobertura de cinco años confirmados.
