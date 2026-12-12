# Datos del proyecto

Los archivos se obtienen del material del proyecto en Canvas. No se redistribuyen en este repositorio. Conservar los originales sin sobrescribirlos.

## Ubicación local sugerida

| Ruta | Archivo original |
| --- | --- |
| `datos/local/foodcom/recipes.parquet` | Catálogo de recetas Food.com. |
| `datos/local/foodcom/reviews.parquet` | Reseñas; disponibles pero fuera del alcance analítico elegido. |
| `datos/local/wearable/dispositivos.csv` | Relojes y sus vínculos con usuarios. |
| `datos/local/wearable/comidas.csv` | Recetas preparadas registradas por usuario. |
| `datos/local/wearable/sesiones.jsonl` | Actividades registradas. |
| `datos/local/wearable/mediciones/AAAA-MM-DD/HH.jsonl.gz` | Mediciones agrupadas por fecha y hora de recepción. |

La captura de Windows puede ocultar la extensión `.gz`. El formato completo se toma del diccionario del profesor. No renombrar o descomprimir masivamente los archivos antes de verificar su extensión real.

## Disponibilidad y evidencia en E1

| Fuente | Filas físicas | Tamaño exacto, bytes |
| --- | ---: | ---: |
| recipes.parquet | 522517 | 178723234 |
| reviews.parquet | 1401982 | 173762142 |
| dispositivos.csv | 315 | 19833 |
| comidas.csv | 22106 | 1006514 |
| sesiones.jsonl | 4840 | 779391 |
| mediciones/ | Pendiente de medir | Pendiente de medir |

Las cifras son anteriores a limpieza. `inventario_fuentes.json` conserva hashes SHA-256 y la fecha de inspección para identificar los archivos usados, sin incluir sus registros. La captura de pantalla no permite inferir el tamaño total, número de días completo o número de mediciones.

## Reglas semánticas que deben conservarse

- `AuthorId` en recetas identifica al autor de la receta; en comidas identifica a quien la registra. No son roles intercambiables.
- Todas las marcas originales están en UTC. El día analítico es local según la zona del usuario; los cambios de horario alteran la duración del día.
- La carpeta de mediciones se organiza por recepción, no por momento de medición. Deben revisarse también archivos de recepción posteriores al intervalo analizado.
- Pulso S usa `device_id`, `ts_medicion`, `ts_recepcion`, `frecuencia_cardiaca`, `pasos`, `calorias`.
- FitBand 2 usa `dev`, `timestamp` (epoch en milisegundos), `received_at`, `fc`, `steps`, `kcal`.
- Pasos y calorías son incrementos desde la medición anterior. Fuera de sesiones, Pulso S mide cada minuto y FitBand 2 cada cinco; durante las sesiones ambos miden cada diez segundos.
- No sumar calorías de las sesiones y de las mediciones como fuentes independientes de gasto.
- Las recetas con calorías cero no admiten cálculo de gramos por 100 kcal. La validez de cada indicador tiene su propio denominador.

## Muestra prevista para E2

1. Una vez recibidas las mediciones, inventariar todos los archivos y registrar fechas, filas, bytes comprimidos y problemas de lectura.
2. Seleccionar de forma determinista hasta 50 usuarios con al menos un vínculo, ordenando `AuthorId` y tomando los primeros 50. Conservar la lista seleccionada y la regla usada; no elegir usuarios por el resultado de su comparación.
3. Mantener el período completo disponible, aproximadamente 60 días, para contar con historia y ventana de comparación. Procesar los lotes de recepción necesarios hasta la fecha de corte fijada; no filtrar solo por el nombre de la carpeta.
4. Cargar comidas y sesiones de esos usuarios, sus vínculos y las recetas referidas. Conservar las referencias desconocidas como incidencias.
5. Verificar cuántos días y usuarios cumplen cobertura, historia y tamaño mínimo de cada grupo. Si son insuficientes, ampliar la muestra o revisar los umbrales con justificación en `decisiones.md`.

## Pendiente antes de la implementación

Verificar volumen real de mediciones; distribución de retrasos; coherencia de los incrementos; conflictos entre relojes; suficiente cobertura por usuario y día; unidades y base común de las columnas nutricionales; comportamiento de duraciones ISO 8601. Un fallo en estos controles debe quedar documentado y no resolverse inventando valores.


## Ejecución de E2

Descomprimir `mediciones.zip` dentro de `datos/local/wearable/` de modo que la ruta efectiva sea `datos/local/wearable/mediciones/2007-12-16/05.jsonl.gz`. Conservar los archivos gzip individuales comprimidos. Alternativamente, usar directamente la carpeta original `datos_proyecto_INF3862` indicando su ruta en `RUTA_DATOS` del notebook. Se requieren recetas, dispositivos, sesiones, comidas y mediciones. Las reseñas quedan fuera del caso de uso.

La ejecución publicada usa 1.449 archivos en 61 carpetas de recepción. Se incluyen todos los lotes disponibles, después se filtra por los relojes de 50 usuarios. El notebook registra los hashes y tamaños de sus entradas, los identificadores seleccionados, el período, el corte de recepción y los conteos en `evidencia/manifiesto.json` dentro de cada versión. Las fechas del programa se expresan según la zona horaria histórica del usuario. La medición del volumen total cuenta líneas físicas JSONL. Los Parquet de usuario-día y comida se guardan por mes local y las mediciones limpias por mes UTC.

## Ejecución de E3

Usar los mismos archivos de Canvas y la misma ubicación indicada para E2. Ejecutar todas las celdas del [notebook de E3](../entregas/E3/src/E3_Matias_Pozo.ipynb) siguiendo las [instrucciones del repositorio](../README.md). Las secciones 1 a 6 reproducen el procesamiento de E2 y las secciones 7 a 11 construyen la tabla de modelamiento, calculan los indicadores y generan el dashboard.

La muestra conserva los 50 usuarios de E2 y sus 53 dispositivos. La tabla `gold/modelamiento.parquet` contiene 2.680 filas, una por usuario y fecha local cerrada. Se mantienen los días sin comidas o con cobertura insuficiente para poder revisar cuántos registros cumplen los criterios de comparación.

### Disponibilidad de los datos

- **Mediciones.** Cada día se cierra 48 horas después de su término en la zona horaria del usuario. Antes de eliminar duplicados, se seleccionan las mediciones recibidas hasta ese cierre. La última recepción válida de la muestra corresponde al 14/02/2008 a las 12:59:01 UTC y el último día local cerrado es el 11/02/2008.
- **Actividad.** Se exige cobertura en al menos el 75 % de los bloques de cinco minutos del día. Los pasos se comparan con la mediana de los 28 días anteriores, siempre que al menos 14 tengan cobertura suficiente. Los días con pasos iguales a la mediana se clasifican como similares.
- **Recetas.** Se verifica que `DatePublished` sea anterior o igual a la fecha y hora de la comida. De las 3.529 comidas de la tabla de hechos de E2, 908 se registraron antes de que se publicara la receta y 5 carecen de enlace con el catálogo. De las 2.616 restantes, 2.567 corresponden a días cerrados.

Los archivos de comidas y sesiones sólo indican la hora del evento. Se supone que los datos estaban disponibles al registrarse. El catálogo permite verificar la fecha de publicación de cada receta, pero carece de un historial de cambios de sus atributos.

### Períodos de análisis

| Período | Fechas locales | Filas de usuario-día | Uso |
| --- | --- | ---: | --- |
| Histórico | 17/12/2007 al 28/01/2008 | 1.981 | Calcular el promedio personal y el promedio por nivel de actividad. |
| Reserva | 29/01/2008 al 31/01/2008 | 149 | Permitir que se cierren los días del histórico antes de evaluar. |
| Evaluación | 01/02/2008 al 11/02/2008 | 550 | Comparar los indicadores observados con los promedios históricos. |

El [dashboard](../entregas/E3/anexos/dashboard.html) compara a quienes tienen al menos tres días válidos de mayor actividad y tres de menor actividad por indicador durante febrero. Nueve usuarios cumplen este criterio. Para evaluar los promedios se exigen esos mínimos en el período histórico y al menos un día válido durante la evaluación. En este caso participan 25 usuarios.

### Archivos generados y verificación

El archivo `datos/procesados/E3/ACTUAL` contiene el identificador de la última ejecución completa. En `datos/procesados/E3/versiones/<id>/` se guardan la tabla de modelamiento, las medias históricas, los contrastes personales, el dashboard y el manifiesto. Los archivos originales y los resultados individuales se conservan localmente.

Los [anexos de E3](../entregas/E3/anexos/) incluyen los controles del [catálogo](../entregas/E3/anexos/catalogo.csv) y del [cierre diario](../entregas/E3/anexos/control_cierre.csv), el resumen por [período](../entregas/E3/anexos/periodos.csv), los [indicadores](../entregas/E3/anexos/indicadores.csv), el [análisis de sensibilidad](../entregas/E3/anexos/sensibilidad.csv) y la [comparación con la referencia](../entregas/E3/anexos/referencia.csv).

Para reproducir la entrega, conservar los archivos de Canvas, las versiones de E2 y E3 de la misma ejecución, el notebook y `uv.lock`. Al ejecutar nuevamente con las mismas fuentes y reglas, la última celda compara las huellas SHA-256 de la tabla ordenada y de los seis CSV con el [manifiesto de E3](../entregas/E3/anexos/manifest.json). Para esta comparación, los valores decimales de la tabla se expresan con ocho posiciones.
