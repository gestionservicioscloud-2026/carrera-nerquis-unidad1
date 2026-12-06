# Taller · Integración de aplicaciones en «Café Nube»

> IFT 320 · Gestión de Servicios Cloud A · Semana 6 · Unidad 3, Tema 2.1

| Campo | Valor |
|---|---|
| Nombre completo | Nerquis Alexander Carrera Gaibor |
| Usuario de GitHub | @Nerquis2025 |
| Paralelo | B |
| Número de lista | 02 |
| Puerto usado en la parte 3 | 8002 |

## Archivos de esta carpeta

| Archivo | Para qué sirve |
|---|---|
| `datos/pedidos.csv` | Pedidos exportados por la caja. |
| `datos/ventas_por_producto.txt` | Cálculo de las ventas por producto. |
| `datos/cafe.db` | Base de datos compartida de insumos. |
| `datos/menu.json` | Menú publicado mediante la API. |
| `evidencias/` | Capturas completas de las cuatro actividades. |

---

## Parte 1 — Transferencia de archivos: de la caja a contabilidad

**Evidencia:** `evidencias/01-ventas.png`

![Evidencia Parte 1](evidencias/01-ventas.png)

### (a) ¿Cuánto vendió Café Nube en total y cuánto por producto?

| Producto | Ventas (USD) |
|---|---:|
| Café americano | 4.50 |
| Jugo natural | 5.40 |
| Sanduche mixto | 8.25 |
| **Total** | **18.15** |

Café Nube obtuvo ventas totales de $18.15. El producto que generó más ingresos fue el sanduche mixto, seguido del jugo natural y el café americano.

### (b) Si la caja agrega una columna `descuento` entre `producto` y `cantidad`, ¿el total cambia, da error o queda igual? ¿Por qué? ¿Qué acuerdo deberían tener la caja y contabilidad para evitarlo?

El cálculo daría un resultado incorrecto porque el comando utiliza las posiciones de las columnas para multiplicar la cantidad por el precio. Al insertar la columna descuento, las posiciones cambian y el programa ya no toma los datos correctos.

Para evitar este problema, la caja y contabilidad deberían acordar una estructura fija para el archivo CSV y comunicar cualquier modificación antes de realizarla. También deberían actualizar el programa de cálculo cuando cambie el formato.

---

## Parte 2 — Base de datos compartida: caja y bodega

**Evidencia:** `evidencias/02-sqlite.png`

![Evidencia Parte 2](evidencias/02-sqlite.png)

### (a) ¿Cuánto pan ve la bodega después de la venta y cuánto tardó en enterarse?

Inicialmente había 40 unidades de pan. Después de registrar la venta de cinco sanduches, quedaron 35 unidades. La bodega pudo consultar el cambio inmediatamente después de que la caja guardó la modificación en la base de datos compartida.

### (b) Una ventaja y un riesgo concreto de este estilo para Café Nube.

- **Ventaja:** la caja y la bodega pueden consultar la misma información actualizada, evitando trabajar con inventarios diferentes.
- **Riesgo:** si una aplicación cambia el nombre o la estructura de una columna, la otra aplicación puede dejar de funcionar correctamente porque depende de la misma base de datos.

---

## Parte 3 — Invocación remota: la API del menú

**Evidencia:** `evidencias/03-api.png`

![Evidencia Parte 3](evidencias/03-api.png)

### (a) ¿Qué código HTTP devolvió cada consulta y qué significa cada uno?

| Consulta | Código | Significado |
|---|---|---|
| `menu.json` | 200 | El servidor encontró el archivo y respondió correctamente. |
| `precios.json` | 404 | El archivo solicitado no existe. |
| `menu.json` con el servidor apagado | 7 (curl) | No fue posible establecer la conexión con el servidor. |

### (b) ¿Qué le pasa a la app móvil cuando la API está apagada y qué servicio de AWS usarías para publicar esta API?

Cuando la API está apagada, la aplicación móvil no puede consultar el menú ni obtener los precios. Para publicar y administrar esta interfaz utilizaría Amazon API Gateway, que permite exponer las API para que otras aplicaciones puedan acceder a sus funciones.

---

## Parte 4 — Mensajería: pedidos para cocina y caja

**Evidencia:** `evidencias/04-colas.png`

![Evidencia Parte 4](evidencias/04-colas.png)

### (a) ¿Por qué la app móvil no tuvo que esperar a que la cocina estuviera atendiendo?

Porque los pedidos se guardan en una cola de mensajes. De esta manera, la aplicación móvil puede continuar funcionando y la cocina puede procesarlos cuando esté disponible.

### (b) ¿Qué pasa con los pedidos de la caja si la cocina se cae?

Los pedidos de la caja permanecen guardados en su propia cola. Por eso, si la cocina deja de funcionar, la caja puede seguir recibiendo los pedidos sin perderlos.

### (c) ¿Qué servicios de AWS harían el papel de `entrada/` y de las dos colas?

Utilizaría Amazon SNS para distribuir los mensajes y Amazon SQS para mantener las colas de cocina y caja. Así, cada aplicación puede recibir y procesar los pedidos de manera independiente.

---

## Parte 5 — Recomendación al dueño

| Necesidad de Café Nube | Estilo que recomiendo | Justificación (2 criterios) | Servicio de AWS |
|---|---|---|---|
| Antes de cobrar, la caja debe confirmar al instante si queda pan. | Base de datos compartida | La información está disponible inmediatamente y las aplicaciones consultan los mismos datos. | Amazon RDS |
| Al cierre del día, contabilidad recibe todas las ventas. | Transferencia de archivos | Permite enviar los datos por lotes y utilizar un formato CSV sencillo para el intercambio. | Amazon S3 |
| Un pedido de la app móvil debe avisar a cocina, caja y al programa de puntos, aunque alguno esté caído. | Mensajería | Reduce el acoplamiento entre aplicaciones y permite procesar los mensajes de forma asíncrona. | Amazon SNS + SQS |

### Conclusión

La integración de aplicaciones permite que Café Nube trabaje de una manera más organizada, porque conecta la caja, la bodega, la cocina y la contabilidad. Cada estilo tiene una utilidad diferente dependiendo de la necesidad del negocio. Considero que la mensajería es especialmente importante para los pedidos, porque permite que las aplicaciones continúen trabajando aunque alguna tenga problemas.

---

## Autoevaluación

- [x] Respondí todas las preguntas (a), (b) y (c) de las partes 1 a 4.
- [x] Incluí capturas de las cuatro actividades y evité mostrar contraseñas.
- [x] Registré al menos 5 commits etiquetados con el nombre de la carpeta.
- [ ] La revisión automática de Actions aparece en verde. *(Marcar únicamente después de comprobarlo en GitHub.)*

---

## Referencias

OpenAI. (2026). ChatGPT. Asistencia para organizar y redactar las respuestas del taller.
https://chatgpt.com/
