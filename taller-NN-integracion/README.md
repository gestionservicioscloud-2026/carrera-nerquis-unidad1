# Los cuatro estilos de integración

Estudiante: Nerquis Alexander Carrera Gaibor  
Usuario del servidor: `user02`

## Parte 1 — Transferencia de archivos

**a)** El total de las ventas del día fue de $1095.

**b)** Al cambiar el orden de las columnas, obtuve 0 y el código de salida fue 0. No apareció ningún error porque `awk` siguió sumando la tercera columna, que ahora contiene nombres de productos. Las aplicaciones deberían acordar el orden, nombre y tipo de las columnas, y validar el formato antes de procesarlo.

Evidencia: `evidencias/01-archivos.png`.

## Parte 2 — Base de datos compartida

**a)** El inventario inicialmente tenía cinco laptops. Después de registrar una venta, la cantidad observada fue cuatro. El cambio queda disponible para la otra aplicación al confirmar la transacción con `commit()` y realizar una nueva consulta.

**b)** Las aplicaciones ganan acceso a datos centralizados y actualizados, pero dependen de la misma estructura de la base de datos. Si ventas renombra `qty`, las consultas que utilizan ese nombre pueden fallar. Por eso deben coordinar los cambios del esquema.

Evidencia: `evidencias/02-bd.png`.

## Parte 3 — Invocación remota (API)

**a)** Los resultados observados fueron HTTP 200 al solicitar un archivo existente, el JSON `{"prod":"laptop","precio":850}` al consultar su contenido, HTTP 404 al solicitar `mouse.json` y código de salida 7 de curl al intentar conectarse después de detener el servidor. El 7 no es un código HTTP: indica un fallo de conexión.

**b)** Si el servidor está caído, el cliente no puede obtener la información en ese momento. Esto demuestra la dependencia de la comunicación síncrona. Utilizaría Amazon API Gateway para publicar la API y un servicio backend para atender las solicitudes.

Evidencia: `evidencias/03-api.png`. El puerto utilizado fue 8002. Al intentar iniciar una segunda instancia apareció `Address already in use`; el servidor que ya estaba activo respondió a las consultas y luego se detuvo.

## Parte 4 — Mensajería

**a)** El productor puede continuar trabajando sin esperar al consumidor, porque los pedidos quedan guardados en la cola hasta que se procesan. Se comprobó que los tres mensajes pasaron de `cola/` a `procesados/`.

**b)** Amazon SQS cumple la función de la cola de mensajes y permite desacoplar al productor del consumidor.

Evidencia: `evidencias/04-mensajeria.png`.

## Parte 5 — Elige la integración

| Escenario | Estilo | Topología | Servicio de AWS | Justificación |
|---|---|---|---|---|
| La factura electrónica debe ser autorizada por el SRI antes de entregarla al cliente. | Invocación remota | Punto a punto | Amazon API Gateway y AWS Lambda | **Sincronía:** el proceso de entrega depende de recibir una autorización favorable, aunque la autorización se consulte posteriormente. **Oportunidad del dato:** conviene conocer el estado cuanto antes para evitar retrasos. **Acoplamiento:** si el SRI no está disponible, se necesitan reintentos controlados y no se debe entregar la factura como autorizada. |

Esta es una arquitectura propuesta para el taller, no una descripción de la infraestructura real del SRI.

## Autoevaluación

- [x] Respondí las preguntas (a) y (b) de las partes 1 a 4.
- [x] Mis capturas muestran mi usuario y mi puerto, y no muestran contraseñas.
- [ ] Hice al menos 5 commits etiquetados con el nombre de la carpeta.
- [ ] La revisión automática de Actions aparece en verde.

## Fuentes y apoyo

- Instrucciones de la actividad «Los cuatro estilos», publicadas en Canvas.
- OpenAI, ChatGPT (3 de diciembre de 2026): apoyo para comprender comandos, solucionar errores de Python y SQLite y organizar las respuestas. Los resultados deben contrastarse con las evidencias propias.
