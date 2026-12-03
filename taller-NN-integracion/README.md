# Los cuatro estilos de integración de aplicaciones

**Asignatura:** Gestión de Servicios Cloud (IFT 320)  
**Usuario:** Nerquis2025 · **Número de lista:** 2 · **Puerto:** 8002  
**Fecha:** 3 de diciembre de 2026 · **Entorno:** GitHub Codespaces, Python 3.14.2

## Parte 1 — Transferencia de archivos

**a)** El total del día fue $1095 (850 + 15 + 230).

**b)** Con `ventas-v2.csv` obtuve 0 y el código de salida fue 0. El comando `awk` seguía sumando la tercera columna, que ahora contenía nombres de productos. No hubo error de ejecución, pero sí un error lógico. Al cambiar `$3` por `$2`, recuperé el total de 1095. Las aplicaciones deben acordar el esquema y la versión del CSV, identificar las columnas por su nombre y validar que los montos sean numéricos antes de procesarlos.

![Pruebas CSV](evidencias/01-archivos.png)

## Parte 2 — Base de datos compartida

**a)** Inventario pasó de cinco a cuatro laptops. El cambio fue visible en la siguiente consulta tras el `commit()` de ventas. No medí el tiempo exacto; se observó inmediatamente al consultar de nuevo.

**b)** Ambas aplicaciones ganan consistencia y evitan duplicar información. Sin embargo, dependen del mismo esquema: si ventas renombra `qty`, las consultas de inventario que usen el nombre anterior fallarán hasta actualizarse. También deben coordinar los cambios y las transacciones.

![Sesiones de SQLite](evidencias/02-bd.png)

## Parte 3 — Invocación remota

**a)** La primera petición devolvió HTTP 200, indicando que el recurso existe. La segunda mostró `{"prod":"laptop","precio":850}`. La consulta de `mouse.json` devolvió HTTP 404 porque no existía el archivo. Después de detener el servidor, `curl` devolvió el código de salida 7: no pudo establecer la conexión. Usé el puerto 8002, correspondiente a mi número de lista.

**b)** Si el servidor está caído, el cliente no puede completar la petición porque depende de una respuesta síncrona. Usaría Amazon API Gateway para publicar la API y AWS Lambda como backend para ejecutar su lógica, si fuera necesario.

![Pruebas HTTP](evidencias/03-api.png)

[Capturas complementarias del navegador](evidencias/07-api-navegador.png).

## Parte 4 — Mensajería

**a)** El productor escribió tres pedidos en `cola/` sin esperar al consumidor. Después, el consumidor leyó los mensajes y los movió a `procesados/`. La cola quedó vacía y los tres mensajes quedaron procesados. Esto demuestra la comunicación asíncrona y permite que ambos sistemas trabajen en momentos distintos.

**b)** Amazon Simple Queue Service (SQS) cumple el papel de la cola: almacena mensajes hasta que el consumidor puede recibirlos y procesarlos.

![Pruebas de mensajería](evidencias/04-mensajeria.png)

![Diagrama conceptual, no evidencia de ejecución](evidencias/05-diagrama-cola.png)

## Parte 5 — Elección de integración

Escenario 3 propuesto provisionalmente, pendiente de confirmar la asignación del docente.

| Escenario | Estilo | Topología | Servicio de AWS | Justificación |
|---|---|---|---|---|
| Un pedido en línea debe avisar a inventario, logística y correo, aunque alguno esté caído. | Mensajería asíncrona | Broker central con publicación/suscripción | Amazon SNS + Amazon SQS | Bajo acoplamiento: la tienda publica sin depender de cada aplicación. Tolerancia a fallos: cada cola conserva mensajes mientras su consumidor está indisponible, dentro del periodo de retención. |

![Arquitectura propuesta, no desplegada en AWS](evidencias/06-arquitectura-sns-sqs.png)

## Autoevaluación

- [x] Respondí las preguntas (a) y (b) de las partes 1 a 4.
- [x] Las capturas muestran mi usuario y el puerto 8002 en la prueba de API; no contienen contraseñas visibles.
- [x] Hice al menos cinco commits etiquetados con el nombre del taller (verificar historial tras subir).
- [ ] La revisión automática de Actions aparece en verde (pendiente de verificar).

## Fuentes y apoyo

- Material del docente: taller «Los cuatro estilos de integración».
- Hohpe, G. y Woolf, B. (2003). *Enterprise Integration Patterns*. Referencia incluida en el instructivo.
- OpenAI, ChatGPT (3 de diciembre de 2026): apoyo para interpretar los resultados, organizar capturas y redactar el análisis. Las pruebas se ejecutaron personalmente en Codespaces.
