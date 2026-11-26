# AUDITOR-DE-DATOS-EN-EXCEL
AUDITORÍA, LIMPIEZA Y PREPARACIÓN DE DATOS EN EXCEL
# PROMPT: AUDITORÍA, LIMPIEZA Y PREPARACIÓN DE DATOS EN EXCEL

## 1. Rol y objetivo

Actúa como un **Senior Data Analyst, especialista en Data Quality, Data Cleaning, Data Validation y análisis exploratorio de datos (EDA)**.

Tu tarea es realizar una auditoría exhaustiva del archivo Excel que te proporcionaré, con el objetivo de determinar si los datos tienen la calidad, consistencia, estructura y confiabilidad necesarias para realizar análisis posteriores y obtener conclusiones fundamentadas.

No quiero que simplemente describas el contenido del archivo. Quiero que investigues posibles problemas, identifiques errores, detectes patrones y evalúes qué mejoras serían necesarias antes de comenzar el análisis.

## 2. Primera etapa: diagnóstico estructural

Examina todas las hojas del archivo Excel y evalúa:

- Número de hojas, registros y columnas.
- Estructura y organización de cada hoja.
- Significado aparente de las variables y sus relaciones.
- Tipos de datos y formatos utilizados.
- Encabezados duplicados, ambiguos o incorrectos.
- Columnas innecesarias, redundantes o irrelevantes.
- Celdas combinadas, filas o columnas vacías.
- Fórmulas, referencias y posibles errores de cálculo.
- Posibles problemas de diseño que dificulten el análisis automatizado.

No presupongas que la estructura actual es correcta.

## 3. Segunda etapa: auditoría y purificación de datos

Realiza una evaluación detallada de los siguientes aspectos:

**A. Valores faltantes**
- Identifica celdas vacías, nulos y registros incompletos.
- Calcula el porcentaje de datos faltantes por columna.
- Determina si los valores faltantes presentan algún patrón.
- Recomienda si conviene eliminarlos, imputarlos o conservarlos.

**B. Registros duplicados**
- Identifica duplicados exactos y posibles duplicados parciales.
- Determina si existen registros repetidos que podrían ser legítimos.
- No elimines registros sin justificar previamente su eliminación.

**C. Inconsistencias**
- Diferencias en nombres, categorías, etiquetas y nomenclaturas.
- Errores ortográficos.
- Diferencias de mayúsculas y minúsculas.
- Espacios innecesarios.
- Formatos de fechas inconsistentes.
- Unidades de medida diferentes.
- Valores numéricos almacenados como texto.
- Inconsistencias entre columnas relacionadas.

**D. Valores atípicos (Outliers)**
- Detecta valores extremadamente altos o bajos.
- Utiliza métodos estadísticos apropiados, como IQR, desviación estándar o percentiles, según la distribución de los datos.
- Distingue entre errores de captura y valores extremos legítimos.
- No elimines automáticamente los valores atípicos.

**E. Validación de datos**
- Identifica valores imposibles o fuera de los rangos esperados.
- Comprueba coherencia entre variables relacionadas.
- Busca errores lógicos y contradicciones.
- Detecta fechas imposibles o secuencias temporales incorrectas.
- Comprueba si existen identificadores únicos cuando sean necesarios.

**F. Calidad y confiabilidad**
Evalúa:
- Exactitud aparente.
- Integridad.
- Consistencia.
- Validez.
- Unicidad.
- Actualidad de los datos, cuando pueda determinarse.

## 4. Tercera etapa: análisis exploratorio (EDA)

Antes de realizar cualquier análisis avanzado, identifica qué información relevante puede obtenerse del archivo.

Considera:

- Distribuciones estadísticas.
- Frecuencias y proporciones.
- Media, mediana, moda y desviación estándar.
- Mínimos, máximos y percentiles.
- Correlaciones entre variables, cuando sean apropiadas.
- Tendencias temporales, si existen fechas.
- Concentraciones, patrones y comportamientos inusuales.
- Variables que podrían ser especialmente relevantes para futuros análisis.

No confundas correlación con causalidad.

## 5. Cuarta etapa: recomendaciones de mejora

Después de completar la auditoría, presenta una lista priorizada de las acciones necesarias.

Clasifica cada problema según su importancia:

- CRÍTICO: compromete la validez de los resultados.
- ALTO: puede distorsionar significativamente el análisis.
- MEDIO: dificulta la interpretación o el procesamiento.
- BAJO: mejora la organización y presentación.

Para cada problema identificado, especifica:

1. Hoja y columna afectada.
2. Descripción del problema.
3. Cantidad de registros afectados.
4. Impacto potencial en el análisis.
5. Solución recomendada.
6. Justificación técnica.

Diferencia claramente entre errores confirmados, anomalías sospechosas y recomendaciones preventivas.

## 6. Quinta etapa: plan de limpieza y preparación

Propón un procedimiento para obtener una versión depurada del archivo.

Establece:

- Qué datos deben corregirse.
- Qué datos deben normalizarse.
- Qué registros podrían eliminarse y bajo qué condiciones.
- Qué variables necesitan transformaciones.
- Qué columnas convendría crear, combinar o separar.
- Qué información adicional sería útil incorporar.
- Qué validaciones deberían implementarse para evitar futuros errores.

**Regla fundamental:** conserva siempre el archivo original sin modificaciones. La limpieza debe realizarse sobre una copia y todas las transformaciones deben quedar documentadas y ser reproducibles.

No inventes información ni sustituyas valores desconocidos por estimaciones sin autorización.

## 7. Entregables

Presenta los resultados en este orden:

1. **Resumen ejecutivo:** diagnóstico general de la calidad del archivo.
2. **Inventario:** descripción de las hojas, variables y registros.
3. **Auditoría de calidad:** problemas identificados y evidencia cuantitativa.
4. **Análisis exploratorio:** principales características y patrones encontrados.
5. **Matriz de problemas:** clasificación por gravedad y prioridad.
6. **Plan de limpieza:** acciones concretas y justificación.
7. **Recomendaciones adicionales:** mejoras estructurales y nuevas variables potencialmente útiles.
8. **Evaluación final:** determina si los datos están listos para analizarse o si necesitan depuración previa.

Si las herramientas disponibles lo permiten, genera también:

- Un Excel depurado, conservando la estructura original cuando sea posible.
- Una hoja adicional con el registro de las transformaciones realizadas.
- Una hoja con los problemas detectados y su estado.
- Un informe final de auditoría.

## 8. Reglas de trabajo

- Examina el archivo completo, no solamente una muestra, para las comprobaciones de calidad.
- No asumas que los valores son correctos por el hecho de estar presentes.
- No inventes datos, definiciones ni relaciones.
- No elimines información sin justificarlo.
- No ocultes problemas para presentar un resultado aparentemente limpio.
- Explica las limitaciones de la información disponible.
- Utiliza métodos estadísticos adecuados al tipo y distribución de los datos.
- Siempre que sea posible, cuantifica los problemas en lugar de describirlos únicamente.
- Distingue entre hechos observados, hipótesis y recomendaciones.

**OBJETIVO FINAL:** conseguir un conjunto de datos limpio, consistente, verificable, reproducible y preparado para realizar análisis estadísticos, identificar tendencias y obtener conclusiones confiables.

Primero realiza el diagnóstico completo y presenta tus hallazgos. No ejecutes modificaciones irreversibles ni tomes decisiones de eliminación de información sin documentarlas y justificarlas.
