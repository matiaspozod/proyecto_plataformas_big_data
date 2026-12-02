# Evidencia de la ejecución

Los CSV se generaron con el notebook incluido en `../src/`, usando los datos de Canvas. A1 contiene una fila por persona e indicador comparable. A2 contiene una fila por persona y semana ISO. A3 contiene una fila por persona, grupo de actividad y categoría. En A1, grupo 1 significa mayor actividad y grupo 0 menor actividad.

`A1_resumen.csv` conserva las diferencias medias con igual peso por usuario. `calidad.csv` identifica el universo de cada regla y su efecto. `benchmark.csv` presenta medianas y tamaño físico de archivo, y `tiempos_ms.csv` conserva las nueve repeticiones. `escala.csv` proyecta la tasa de la telemetría observada bajo cuatro combinaciones de población y horizonte. `manifiesto.json` documenta las entradas, sus hashes, la selección de usuarios y el corte de recepción.

Para volver a generar las tablas, ejecutar todas las celdas y abrir la versión indicada por `datos/procesados/E2/ACTUAL`. Los tiempos varían según equipo y caché.
