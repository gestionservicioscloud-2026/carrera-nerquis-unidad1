# Bitácora de trabajo — Semana 6

## Taller: Integración de aplicaciones en Café Nube

**Estudiante:** Nerquis Alexander Carrera Gaibor
**Usuario:** Nerquis2025
**Número de lista:** 02
**Repositorio:** `gestionservicioscloud-2026/carrera-nerquis-unidad1`

### Problema encontrado

Durante la preparación del tercer commit, Git mostró el siguiente error:

`fatal: pathspec 'taller-02-integracion-cafe/evidencias/03-api.png' did not match any files`

El problema ocurrió porque intenté agregar una captura que todavía no había guardado en la carpeta de evidencias.

### Solución aplicada

Revisé la ruta indicada y comprobé que el archivo de la captura no existía todavía. Identifiqué que primero debía guardar la imagen dentro de la carpeta `evidencias/` y después agregarla con `git add`.

### Aprendizaje

Aprendí que Git solamente puede agregar archivos que existen en la ruta indicada. También comprendí que es importante revisar las rutas y comprobar que las evidencias estén guardadas antes de preparar un commit.

### Actividades realizadas

- Transferencia de archivos CSV y cálculo de ventas.
- Creación y consulta de una base de datos SQLite compartida.
- Publicación y consulta de una API mediante HTTP.
- Simulación de mensajería mediante colas.
- Selección de estilos de integración para Café Nube.

## Taller NN - Opciones Cloud

### Fecha: 10/12/2026

Durante el desarrollo del taller realizamos una comparacion
entre equipos propios, IaaS, PaaS y dos modalidades de SaaS
para implementar un asistente legal con inteligencia artificial.

### Dificultades encontradas

- Encontrar precios de equipos que cumplan con las
  especificaciones solicitadas.
- Identificar los precios de los servicios cloud sin IVA.
- Un error TypeError durante la identificacion de la
  alternativa mas economica mediante Python.
- Medir la latencia desde Ecuador y no desde Codespaces.

### Soluciones aplicadas

- Consultamos diferentes proveedores y registramos los
  precios disponibles con sus fuentes.
- Utilizamos openpyxl para completar la plantilla Excel
  sin modificar las formulas originales.
- Corregimos el error de Python mediante una funcion lambda.
- Utilizamos CloudPing desde el navegador local y obtuvimos
  una latencia de 92 ms hacia AWS Virginia.

### Resultados preliminares

SaaS por tokens presenta el menor costo entre las cuatro
alternativas calculadas. Los equipos propios obtuvieron
la mejor puntuacion en la matriz no monetaria: 4.25/5.

### Pendientes

Completar la cotizacion del servidor y su garantia de cinco
anios, validar las tarifas pendientes y finalizar el informe.

### Uso de inteligencia artificial

Se utilizo ChatGPT como apoyo para la investigacion,
los comandos de Python, la revision de calculos y
la organizacion de la documentacion.

