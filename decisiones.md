# Registro de decisiones

| Fecha | Decisión | Alternativas consideradas | Motivo | Entrega inicial / cambio |
| --- | --- | --- | --- | --- |
| 2026-11-16 | Comparar recetas registradas entre días de mayor y menor actividad dentro del usuario. | Dashboard general, recomendador, predicción de continuidad. | Pregunta concreta, integración útil entre fuentes y producto descriptivo viable. | E1 / inicial |
| 2026-11-16 | Usar recetas, comidas, dispositivos, sesiones y mediciones; excluir reseñas del alcance. | Incorporar calificaciones y textos. | Las reseñas no son necesarias para la pregunta elegida. | E1 / inicial |
| 2026-11-16 | Indicadores: proteína y fibra por 100 kcal, tiempo de preparación. | Calorías consumidas y balance energético. | Describen recetas; no requieren asumir que los registros capturan toda la dieta o todo el gasto. Validar unidades antes de implementar. | E1 / inicial |
| 2026-11-16 | Promediar comidas dentro de cada día y días dentro de cada grupo, sin ponderar por porciones. | Promedio de todas las comidas juntas, ponderación por porciones. | La unidad principal es usuario-día; evita sobreponderar días con más registros. | E1 / inicial |
| 2026-11-16 | Comparar pasos con mediana de los 28 días calendario anteriores; exigir 14 días válidos. | Umbral absoluto de pasos, mediana del período completo. | Clasificación relativa y solo con historia anterior; revisar disponibilidad al recibir mediciones. Igualdad se clasifica como similar. | E1 / inicial |
| 2026-11-16 | Exigir cobertura de al menos 75% de intervalos de cinco minutos. | Contar muestras o asumir que un faltante es cero. | Frecuencias distintas y sesiones de diez segundos hacen inadecuado usar el número bruto de muestras. Umbral provisional. | E1 / inicial |
| 2026-11-16 | Al menos tres días por grupo y métrica para una comparación. | Mostrar cualquier diferencia disponible. | Evitar comparaciones apoyadas en un único día; no es un criterio de significación estadística. | E1 / inicial |
| 2026-11-16 | Modelo operacional relacional; separar reloj e historial de vínculos. | Documento único por usuario, vínculo sobrescrito. | Integridad, transacciones y atribución temporal de los eventos. | E1 / inicial |
| 2026-11-16 | Hechos usuario-día y comida; agregar fuentes antes de cruzarlas. | Unir mediciones y comidas directamente. | Evitar multiplicación de filas y sumas infladas; conservar detalle por receta. | E1 / inicial |
| 2026-11-16 | Conservar crudos y usar Parquet dimensional por mes; sin Lakehouse inicialmente. | Delta/Iceberg, particiones por usuario o por día. | Solución local simple; menos archivos pequeños. Reevaluar necesidad de gestión transaccional sobre archivos. | E1 / inicial |
| 2026-11-16 | Cierre a 48 h del final del día local y corrección dirigida de atrasos posteriores. | Streaming, ignorar atrasos, ventana rígida sin corrección. | El objetivo tolera actualización diaria; preservar exactitud y revisar también los 28 días siguientes afectados por la referencia. | E1 / inicial |
| 2026-11-16 | Publicar conjuntos completos de archivos mediante manifiesto; servir resumen a la app. | Leer archivos mientras se sobrescriben; calcular el historial en cada solicitud. | Evitar mezclar versiones y competir con la operación. | E1 / inicial |
| 2026-11-16 | Recetas desconocidas con clave 0; duplicados idénticos se eliminan en limpio. | Borrar todo registro problemático o imputar nutrientes. | Se observaron 48 comidas huérfanas y 48 sesiones duplicadas; mantener trazabilidad y denominadores. | E1 / inicial |
| 2026-11-16 | Declarar volumen real de mediciones pendiente y crecimiento como escenario. | Estimar filas reales desde la captura. | La carpeta no estuvo disponible; la captura no demuestra su volumen ni contenido. | E1 / inicial |

Los parámetros iniciales no son resultados empíricos ni recomendaciones de salud. Todo cambio conservará la decisión anterior, su motivo y la entrega en la que se modificó.


## Entrega 2

| Fecha | Decisión | Alternativa considerada | Motivo | Etapa y cambio |
| --- | --- | --- | --- | --- |
| 2026-12-01 | Ejecutar ELT con DuckDB local, dos hilos y límite de memoria de 2 GB para el motor. | Spark local o clúster. | El escaneo de los archivos y los hechos de 50 usuarios caben en una máquina. | E2 concreta el motor de E1. |
| 2026-12-01 | Procesar 1.449 lotes de recepción y seleccionar los primeros 50 AuthorId numéricos. | Seleccionar solo días o usuarios con más actividad. | Reproduce la selección definida en E1, preserva historia y permite recuperar registros tardíos. | E2 sustituye el volumen pendiente por mediciones observadas. |
| 2026-12-01 | Calendario local del 17/12/2007 al 12/02/2008, con vínculo que cubra todo el día. | Incluir ambos extremos parciales del extracto y el día de recambio de dispositivo. | Evita usar días de recepción extremos y expone una política conservadora para el enlace temporal. | E2 concreta el período de E1. |
| 2026-12-01 | Conservar el 75 % de cobertura, 14 días válidos en los 28 anteriores, cierre de 48 h y tres días por grupo y métrica. | Relajar umbrales para retener más usuarios. | Existen días comparables en ambos grupos para 30 personas. | E2 verifica los umbrales propuestos en E1. |
| 2026-12-01 | Reconstruir la muestra en un directorio por corrida y publicar un puntero atómico. | Actualizar filas y particiones en el lugar. | Es viable a esta escala y vuelve a calcular días afectados por llegadas tardías. | E2 implementa la publicación por versión de E1. |
| 2026-12-01 | Medir A2 en archivos equivalentes de enero con CSV y Parquet Zstd. | Inferir una mejora sin medir o extrapolar un tiempo de laboratorio. | Permite comparar tamaño y tiempo bajo un control de equivalencia. | E2 incorpora evidencia de rendimiento. |

## Entrega 3 · Datos, evaluación y arquitectura

| Fecha | Decisión | Alternativas consideradas | Motivo y evidencia | Entrega inicial / cambio |
| --- | --- | --- | --- | --- |
| 2026-12-12 | Mantener el dashboard descriptivo con proteína, fibra y tiempo de preparación. | Modelo predictivo diario o recomendador. | La decisión del usuario es revisar preparaciones. El tiempo total de actividad se conoce después de cerrar el día. | E1 confirmada en E3. |
| 2026-12-12 | Construir una fila por usuario y día local cerrado. Incluir días sin indicador y mantener nulos. | Guardar sólo los días clasificables. | Las 2.680 filas cerradas permiten auditar las pérdidas por cobertura, historia y catálogo. | E3 extiende los hechos de E2. |
| 2026-12-12 | Filtrar la recepción al cierre de cada día antes de deduplicar. | Usar todo el extracto disponible al ejecutar. | En 22 días cambia el total de pasos o su disponibilidad y en 18 cambia la clasificación. Una corrección posterior debe quedar versionada. | E3 refina el cierre de E1 y E2. |
| 2026-12-12 | Exigir que la receta estuviera publicada a la hora de la comida. | Usar el catálogo completo de E2. | 908 de 3.529 registros remiten a publicaciones futuras. Entre las mismas nueve personas el contraste de preparación cambia de −18,63 a +4,36 min. | E3 incorpora un control temporal de catálogo. |
| 2026-12-12 | Ajustar hasta el 28 de enero, reservar tres días y evaluar del 1 al 11 de febrero. | Separación aleatoria o división temporal sin reserva. | La reserva permite cerrar el último día histórico en todas las zonas antes de evaluar. Las ventanas usan sólo actividad previa. | E3 introduce evaluación temporal. |
| 2026-12-12 | Usar la media personal como referencia trivial y contrastarla con la media personal por nivel de actividad. | Media de toda la población o del mismo período de evaluación. | Ambas usan los mismos días históricos y se prueban en idénticas filas futuras. La segmentación aumenta el MAE de proteína y fibra y lo reduce en 0,067 min para preparación. | E3 incorpora una referencia temporal. |
| 2026-12-12 | Conservar resultados locales por versión, hashes de entrada y salida, código y entorno fijo. | Sobrescribir archivos o adoptar Delta Lake desde el piloto. | Una sola tarea escritora permite verificar la tabla ordenada y los seis CSV antes de mover el puntero. | E3 amplía la reproducibilidad de E2. |
| 2026-12-12 | Proponer PostgreSQL en RDS, S3, EventBridge Scheduler y DuckDB sobre ECS Fargate. | DynamoDB, Airflow, Delta y Spark en Databricks. | Una actualización diaria y 300 usuarios permiten iniciar con ejecución por lotes y servicio de resultados precalculados. Presupuesto estimado de USD 25 a 55 al mes. | E3 concreta la arquitectura de E1. |
| 2026-12-12 | Ofrecer al usuario sólo su resumen y aplicar un umbral de diez personas en agregados internos del piloto. | Mostrar historiales por persona a producto. | Reduce exposición de las rutinas personales. El resumen académico de nueve usuarios con datos sintéticos se suprimiría en la vista de producción. | E3 define el gobierno del piloto. |
