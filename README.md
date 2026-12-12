# Proyecto del curso

**Pontificia Universidad Católica de Chile**  
**INF3862 — Plataformas Big Data para Data Science**

## Actividad física y características de las recetas registradas

**Alumno:** Matías Pozo Díaz.

## Caso de uso

Una aplicación de recetas basada en Food.com incorpora información de relojes inteligentes y permite que sus usuarios registren qué recetas preparan.

Este proyecto diseña una plataforma de datos para integrar ambas fuentes y construir un dashboard personal. El usuario podrá consultar cómo cambian las características de sus preparaciones entre días de mayor y menor actividad física, y utilizar esa información para planificar sus próximas recetas.

El dashboard combinará:

- **Actividad:** pasos y sesiones registrados por los relojes.
- **Preparaciones:** recetas registradas por cada usuario y momento del registro.
- **Características de las recetas:** información nutricional, categorías y tiempos de preparación disponibles en Food.com.

La pregunta principal es:

**¿Cómo varían las características de las recetas que registra un mismo usuario entre sus días de mayor y menor actividad física?**

Inicialmente se compararán la densidad de proteína, la densidad de fibra y el tiempo de preparación. La clasificación de actividad utilizará el historial de cada persona y considerará la disponibilidad de mediciones.

Los resultados describirán asociaciones entre registros de Food.com y datos sintéticos de relojes. No representan toda la alimentación del usuario ni permiten concluir que la actividad física causa cambios en sus elecciones de recetas.

## Decisiones de diseño

La aplicación y el dashboard requieren formas distintas de trabajar con los datos:

| Necesidad | Diseño propuesto | Justificación |
| --- | --- | --- |
| Registrar comidas, gestionar relojes y consultar el historial reciente. | Modelo operacional relacional, con claves, restricciones y transacciones. | Estas operaciones leen o modifican pocos registros y necesitan respuestas rápidas y consistentes. |
| Comparar muchos días y relacionar actividad con recetas. | Modelo analítico con hechos por usuario-día y por comida, y dimensiones de usuario, fecha y receta. | Permite integrar fuentes y calcular agregaciones históricas. |
| Conservar los datos recibidos y repetir su procesamiento. | Almacenamiento de archivos originales, separado de las tablas preparadas. | Mantiene la trazabilidad y permite revisar errores o modificar reglas. |
| Consultar las tablas analíticas eficientemente. | Parquet columnar y particiones temporales. | Las consultas utilizan determinadas columnas y períodos del historial. |

El catálogo de Food.com también alimentará la tabla operacional de recetas, utilizada para validar las referencias de las comidas registradas. Este recorrido complementa el flujo hacia el almacenamiento analítico mostrado en el diagrama de arquitectura.

Las mediciones y las comidas se agregarán por separado antes de combinar sus resúmenes diarios. Esto evita multiplicar registros al relacionar varias mediciones con varias comidas del mismo usuario.

## Entrega 2 · Pipeline ejecutado

El [informe E2](entregas/E2/informe_E2_Matias_Pozo.pdf) presenta la ingesta, la calidad, las consultas y el experimento de rendimiento. El [notebook ejecutado](entregas/E2/src/E2_Matias_Pozo.ipynb) procesa las cuatro fuentes originales y los lotes horarios del wearable. Selecciona los 50 primeros usuarios por identificador y clasifica su actividad por pasos según la E1. Las [tablas de evidencia](entregas/E2/anexos/) conservan los resultados de esta ejecución.

**Ejecución local.** Instalar uv, descomprimir los datos de Canvas según [datos/README.md](datos/README.md) y ejecutar desde la raíz del repositorio:

```sh
uv sync --frozen
uv run jupyter lab
```

Abrir el notebook y ejecutar todas las celdas en orden. Para otra ubicación, indicar en la primera celda la ruta a la carpeta que contiene `foodcom/` y `wearable/`. En Colab se puede abrir el mismo notebook y seguir la instrucción inicial para instalar DuckDB y montar los datos. El notebook solo requiere los originales de Canvas. Cada corrida genera sus propias tablas en `datos/procesados/E2/versiones/` y publica la versión completa mediante `ACTUAL`.

## Entrega 3 · Datos para ML y arquitectura final

El [informe final](entregas/E3/informe_E3_Matias_Pozo.pdf) integra el diseño de E1 y el procesamiento de E2. El [notebook actualizado](entregas/E3/src/E3_Matias_Pozo.ipynb) incorpora a la capa gold una tabla de modelamiento con 2.680 filas, una por usuario y día local cerrado. A partir de esta tabla se construye el [dashboard](entregas/E3/anexos/dashboard.html) con los tres indicadores definidos en E1.

**¿Cómo se comparan los días?** Para cada usuario se comparan los pasos del día con la mediana de los 28 días anteriores. Se exige al menos un 75 % de cobertura del reloj y 14 días válidos de historia. Se consideran las mediciones recibidas hasta 48 horas después del fin del día local y las recetas que ya estaban publicadas al registrar la comida.

**Resultados.** Entre el 1 y el 11 de febrero de 2008, nueve usuarios tuvieron al menos tres días válidos en cada grupo. En conjunto aportaron 37 días de mayor actividad y 34 de menor actividad.

| Indicador | Mayor actividad | Menor actividad | Diferencia media |
| --- | ---: | ---: | ---: |
| Proteína (g por 100 kcal) | 4,94 | 3,69 | +1,26 |
| Fibra (g por 100 kcal) | 0,89 | 0,80 | +0,09 |
| Tiempo de preparación (minutos) | 18,86 | 14,50 | +4,36 |

La diferencia se calcula primero para cada usuario, restando el promedio de los días de menor actividad al de los días de mayor actividad. Luego se promedian las diferencias individuales y se redondea el resultado. Cada usuario tiene el mismo peso.

**Evaluación temporal.** Se comparó el promedio histórico de cada usuario con su promedio histórico por nivel de actividad. Ambos se calcularon con datos hasta el 28 de enero y se evaluaron en febrero, dejando tres días para el cierre de los registros. La [comparación con la referencia](entregas/E3/anexos/referencia.csv) muestra que separar por actividad redujo el error de preparación en unos cuatro segundos y aumentó el error de las dos densidades nutricionales.

**Arquitectura y operación.** El informe propone una arquitectura en AWS para un piloto de 300 usuarios. Compara alternativas por capa, estima el costo mensual y describe cómo actualizar el dashboard, recuperar cargas fallidas, identificar la versión de los datos y controlar los accesos.

**Ejecución local.** Seguir las instrucciones de instalación de E2 y ejecutar todas las celdas del notebook de E3. Las secciones 1 a 6 reproducen el procesamiento anterior y las secciones 7 a 11 generan la tabla, las comparaciones y el dashboard. El archivo `datos/procesados/E3/ACTUAL` identifica la versión publicada en `datos/procesados/E3/versiones/`.

Para consultar los resultados sin ejecutar el notebook, descargar el [dashboard en formato HTML](entregas/E3/anexos/dashboard.html) desde GitHub y abrirlo en el navegador.

## Entregas

| Entrega | Fecha | Contenido |
| --- | --- | --- |
| E1 — Diseño de datos | 16 de noviembre de 2026 | Objetivo, fuentes y recepción, modelos OLTP/OLAP, consultas y arquitectura inicial. |
| E2 — Ingesta y procesamiento | 30 de noviembre de 2026 | Notebook, capas de datos, reglas de calidad, consultas y análisis de rendimiento y escala. |
| E3 — Datos para el objetivo y arquitectura final | 14 de diciembre de 2026 | Dataset analítico, dashboard, comparación con una referencia y arquitectura con herramientas concretas. |

## Entrega 1

El [informe E1](entregas/E1/informe_E1_Matias_Pozo.pdf) desarrolla los requisitos del enunciado:

1. Objetivo y cinco preguntas guía: resultado, datos, operaciones, exigencias y recursos.
2. Fuentes: unidad de registro, formato, volumen, recepción, problemas y tratamiento del esquema.
3. Modelo operacional: entidades, claves, relaciones y una regla que requiere una transacción.
4. Modelo analítico: granularidad, medidas, dimensiones, ubicación y organización física.
5. Consultas: tres OLTP, tres OLAP y un caso en la frontera entre ambas cargas.
6. Arquitectura inicial: fuentes, recepción, almacenamiento y consumo.

El SQL es aproximado y documenta el diseño. La implementación se desarrollará en E2.

## Datos y disponibilidad

Los datos se obtienen desde Canvas. Las instrucciones de ubicación y selección de la muestra están en [datos/README.md](datos/README.md). Los datasets no se incluyen en el repositorio.

Se inspeccionaron los archivos de recetas, dispositivos, comidas y sesiones. Se identificaron 48 sesiones repetidas y 48 comidas cuyo identificador de receta no aparece en el catálogo.

La carpeta de mediciones no estuvo disponible durante la preparación de E1. Su estructura se documentó a partir del diccionario del curso y de una captura de pantalla. E2 incorpora los archivos horarios completos. Su volumen medido y el efecto de las reglas de calidad se presentan en el informe E2.

Las cantidades observadas se distinguen de los supuestos de crecimiento y de los objetivos de rendimiento.

## Archivos del proyecto

| Ubicación | Contenido |
| --- | --- |
| [entregas/E1/informe_E1_Matias_Pozo.pdf](entregas/E1/informe_E1_Matias_Pozo.pdf) | Informe y anexos de E1. |
| [entregas/E1/informe_E1.md](entregas/E1/informe_E1.md) | Fuente editable del contenido. |
| [entregas/E1/anexos/consultas.sql](entregas/E1/anexos/consultas.sql) | Consultas y justificaciones operacionales y analíticas. |
| [entregas/E1/anexos/](entregas/E1/anexos/) | Diagramas del modelo operacional y la arquitectura. |
| [entregas/E3/informe_E3_Matias_Pozo.pdf](entregas/E3/informe_E3_Matias_Pozo.pdf) | Informe final de E3. |
| [entregas/E3/src/E3_Matias_Pozo.ipynb](entregas/E3/src/E3_Matias_Pozo.ipynb) | Notebook de E2 ampliado con la tabla de modelamiento, la evaluación temporal y el dashboard. |
| [entregas/E3/anexos/dashboard.html](entregas/E3/anexos/dashboard.html) | Dashboard con los tres indicadores y un ejemplo personal. |
| [entregas/E3/anexos/](entregas/E3/anexos/) | Resultados, controles de calidad y manifiesto de la ejecución. |
| [datos/README.md](datos/README.md) | Obtención, ubicación y selección de los datos. |
| [datos/inventario_fuentes.json](datos/inventario_fuentes.json) | Conteos, tamaños y hashes de los archivos inspeccionados. |
| [decisiones.md](decisiones.md) | Decisiones, alternativas consideradas y motivos. |

## Continuidad hacia E3

Los dos hechos y las tres dimensiones de E2 quedan disponibles para construir el dashboard. Los parámetros de cobertura y clasificación, y los cambios entre etapas, se documentan en [decisiones.md](decisiones.md).
