## 3 de diciembre de 2026 — Taller de integración

Durante la práctica de SQLite intenté crear una tabla que ya existía y obtuve `table stock already exists`. También abrí otra conexión sin confirmar la transacción anterior y apareció `database is locked`. Además, escribí un comando de Linux dentro del intérprete de Python, lo que produjo `SyntaxError`.

Para corregir estos problemas, salí del intérprete mediante `exit()`, retomé la práctica y comprobé que la tabla tenía cinco laptops antes de continuar con una segunda sesión SSH. Aprendí a distinguir el indicador `$` de Linux del indicador `>>>` de Python, a confirmar los cambios con `commit()` y a no repetir comandos de creación innecesariamente.

En la parte de API también apareció `Address already in use` en el puerto 8002. Las consultas al servidor que ya estaba activo devolvieron 200 y 404; después de detenerlo con `kill %1`, curl devolvió el código 7.

## 03/12/2026 - Los cuatro estilos de integración

### Problema encontrado
Al modificar el orden de las columnas del CSV, el total fue 0, aunque el código de salida fue 0.

### Solución
Cambié la columna utilizada por awk de $3 a $2 y recuperé el total correcto de 1095 dólares.

### Aprendizaje
Comprendí la importancia de acordar los formatos de intercambio y validar los datos antes de procesarlos.

### Entorno de trabajo
- GitHub Codespaces.
- Usuario: Nerquis2025.
- Python: 3.14.2.
- Puerto: 8002.
- Cuatro estilos de integración ejecutados correctamente.
