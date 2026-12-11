# Taller 03 - Asistente legal con IA: Opciones Cloud

IFT 320 | Gestión de Servicios Cloud A | Unidad 4

## 1. Integrantes y grupo

- Grupo: G02.
- Integrantes:
  - Nerquis Alexander Carrera Gaibor.
  - Luis José Pin Trujillo.
  - Diego Daniel Loza Briones.
- Docente: David Hernán Guevara Guevara.
- Fecha de entrega: 10/12/2026.

## 2. Descripción del proyecto

El GAD Valle Andino necesita implementar un asistente
legal con inteligencia artificial para diez abogados.
En este taller comparamos cinco alternativas tecnológicas
considerando sus costos a tres años, seguridad,
disponibilidad y facilidad de administración.

## 3. Estructura de la carpeta

| Archivo | Contenido |
| --- | --- |
| README.md | Documentación del taller. |
| taller-opciones-cloud.xlsx | Cotizaciones, TCO, sensibilidad y matriz de decisión. |
| informe/ | Carpeta destinada al informe académico. |
| evidencias/01-latencia.md | Resultados de latencia. |
| evidencias/02-evidencia-del-desarrollo.pdf | Evidencia del desarrollo. |
| evidencias/03-validacion-calculos.md | Validación de cálculos. |
| evidencias/04-github-actions.pdf | Evidencia de GitHub Actions. |
| evidencias/05-cotizacion-aws-ec2.pdf | Cotización AWS EC2. |
| evidencias/06-cotizacion-aws-ec2-ondemand.pdf | Cotización AWS EC2 On-Demand. |
| evidencias/07-cotizacion-aws-sagemaker.pdf | Cotización AWS SageMaker. |
| evidencias/08-compra-equipos-precios-publicos.md | Precios públicos de equipos. |
| evidencias/09-revision-servidor-gpu-ups-garantia.md | Revisión del servidor, GPU, UPS y garantía. |

## 4. Opciones cotizadas

| Opción | Proveedor | Producto | Precio sin IVA | Unidad | Fuente | Fecha |
| --- | --- | --- | ---: | --- | --- | --- |
| Equipos propios | Proveedores ecuatorianos | Servidor, GPU, UPS y respaldo | Pendiente | Compra única | Excel | 2026-12-10 |
| IaaS | AWS | EC2 g5.8xlarge | 2.448 | Hora | [AWS](https://aws.amazon.com/ec2/pricing/) | 2026-12-10 |
| PaaS | AWS | SageMaker ml.g5.8xlarge | 3.060 | Hora | [AWS](https://aws.amazon.com/sagemaker/pricing/) | 2026-12-10 |
| SaaS A | OpenAI | API | 0.75 entrada / 4.50 salida | Millón de tokens | [Precios API](https://developers.openai.com/api/docs/pricing) | 2026-12-10 |
| SaaS B | OpenAI | ChatGPT Business | 25.00 | Usuario/mes | [Precios](https://openai.com/business/pricing/) | 2026-12-10 |

Los precios registrados son preliminares. Las fuentes
específicas se encuentran en el Excel. Falta confirmar
el servidor, la garantía y las tarifas pendientes.

## 5. Resultados del TCO a 3 años

| Opción | TCO con IVA (USD) | Sin gastos comunes (USD) | Puesto provisional |
| --- | ---: | ---: | ---: |
| Equipos propios | Pendiente | Pendiente | - |
| IaaS | 99,678.05 | 27,678.05 | 3 |
| PaaS | 100,880.31 | 28,880.31 | 4 |
| SaaS A | 74,213.24 | 2,213.24 | 1 |
| SaaS B | 82,350.00 | 10,350.00 | 2 |

Los gastos comunes de marketing y personal representan
72,000 dólares durante los tres años.

La opción más económica entre las alternativas calculadas
es SaaS A, mediante el pago por tokens.

## 6. Análisis de sensibilidad

| Escenario | Ganador provisional |
| --- | --- |
| Escenario base | SaaS A |
| Infraestructura encendida 24/7 | SaaS A |
| Doble de consultas | SaaS A |
| Compromiso de un año | SaaS A |
| Electricidad al doble | SaaS A |

Mantener las instancias encendidas permanentemente
incrementa considerablemente los costos de IaaS y PaaS.
La comparación definitiva requiere incorporar el costo
completo de los equipos propios.

## 7. Recomendación preliminar

Desde el punto de vista económico, SaaS por tokens
presenta un costo favorable de 74,213.24 dólares
durante tres años. Sin embargo, los equipos propios
obtienen una mejor valoración no monetaria debido
al control de los datos y la personalización del modelo.

| Opción | Puntaje ponderado |
| --- | ---: |
| Equipos propios | 4.25/5 |
| IaaS | 3.75/5 |
| PaaS | 3.55/5 |
| SaaS A | 2.70/5 |
| SaaS B | 2.40/5 |

La medición realizada desde Ecuador hacia AWS Virginia
fue de 92 ms mediante CloudPing.

Antes de adoptar una solución cloud se debe verificar
el cumplimiento de la normativa de protección de datos,
la confidencialidad y la disponibilidad del servicio.

La decisión definitiva queda sujeta a completar las
cotizaciones y verificar las condiciones contractuales.

## 8. Fuentes y autoevaluación

### Fuentes de referencia

- [AWS EC2](https://aws.amazon.com/ec2/)
- [AWS EBS](https://aws.amazon.com/ebs/pricing/)
- [AWS S3](https://aws.amazon.com/s3/pricing/)
- [AWS SageMaker](https://aws.amazon.com/sagemaker/pricing/)
- [Calculadora AWS](https://calculator.aws/)
- [OpenAI API](https://developers.openai.com/api/docs/pricing)
- [OpenAI Business](https://openai.com/business/pricing/)
- [Privacidad empresarial](https://openai.com/business-data/)
- [SPDP Ecuador](https://www.spdp.gob.ec/)
- [CloudPing](https://www.cloudping.info/)

Fecha de investigación: 10/12/2026.
Las fuentes específicas de precios están en el Excel.

### Uso de inteligencia artificial

Se utilizó ChatGPT como herramienta de apoyo para
la investigación, programación, revisión de cálculos
y organización de la documentación.

### Autoevaluación

- [ ] Todas las cotizaciones están completas y verificadas.
- [ ] TCO definitivo comprobado.
- [x] Los pesos de la matriz suman 100%.
- [x] Medición de latencia realizada.
- [ ] Informe académico terminado.
- [ ] README revisado en GitHub.
- [ ] Cinco commits realizados y Actions en verde.
- [ ] Enlace entregado en Canvas.

### Documentos y evidencias

- [Informe académico en PDF](informe/G02-informe-opciones-cloud.pdf)
- [Evidencia del desarrollo](evidencias/02-evidencia-del-desarrollo.pdf)
- [Medición de latencia](evidencias/01-latencia.md)
- [Validación de cálculos](evidencias/03-validacion-calculos.md)
- [GitHub Actions](evidencias/04-github-actions.pdf)
- [Cotización AWS EC2](evidencias/05-cotizacion-aws-ec2.pdf)
- [Cotización AWS EC2 On-Demand](evidencias/06-cotizacion-aws-ec2-ondemand.pdf)
- [Cotización AWS SageMaker](evidencias/07-cotizacion-aws-sagemaker.pdf)
- [Compra de equipos y precios públicos](evidencias/08-compra-equipos-precios-publicos.md)
- [Revisión de servidor, GPU, UPS y garantía](evidencias/09-revision-servidor-gpu-ups-garantia.md)
