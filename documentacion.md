# 🏥 Documentación del Proyecto: Análisis de Reingresos Hospitalarios en Pacientes Diabéticos

Este documento detalla el flujo de trabajo seguido para el procesamiento, limpieza y análisis exploratorio de datos (EDA) del dataset `diabetic_data.csv`.

---

## 1. 🛠️ Configuración y Carga de Datos
**Técnica:** Importación de librerías de ciencia de datos y carga de archivos CSV.
- **¿Por qué?**: Necesitamos un entorno estandarizado. **Pandas** y **Numpy** permiten manipular estructuras tabulares y operaciones numéricas, mientras que **Matplotlib** y **Seaborn** son los estándares de la industria para visualización en Python.

## 2. 🔍 Inspección e Integridad de los Datos
**Técnica:** Análisis descriptivo de dimensiones (`shape`), tipos de datos (`dtypes`) y conteo de valores nulos.
- **¿Por qué?**: Antes de transformar, debemos conocer el terreno. Identificar el volumen de datos (filas/columnas) y la calidad de la información (nulos) evita errores en los cálculos estadísticos posteriores.

## 3. 🧹 Limpieza y Depuración de Datos
**Técnicas aplicadas:**
* **Eliminación de Duplicados:** Se filtraron registros basados en el identificador único `encounter_id`.
* **Tratamiento de Outliers (Método IQR):** Se eliminaron valores extremos en variables como "tiempo en hospital" y "número de procedimientos".
- **¿Por qué?**: Los duplicados sesgan los resultados. Los valores atípicos (outliers) pueden distorsionar los promedios y modelos predictivos; el método **IQR** es una técnica robusta que utiliza los cuartiles para definir límites lógicos de datos "normales".

## 4. 📈 Ingeniería de Características (Estandarización)
**Técnicas aplicadas:**
* **Mapeo Numérico:** Conversión de rangos categóricos de edad a valores continuos.
* **Agrupación ICD-9:** Clasificación de códigos médicos complejos en categorías comprensibles (Circulatorio, Digestivo, etc.).
* **Escalamiento Z-Score:** Normalización del tiempo de hospitalización.
- **¿Por qué?**: Las computadoras procesan mejor los números que el texto. Agrupar diagnósticos reduce la dimensionalidad y facilita la detección de patrones clínicos, mientras que el **Z-Score** permite comparar qué tan lejos está un paciente del promedio general.

## 5. 📊 Análisis Estadístico y Descriptivo
**Técnica:** Análisis de frecuencias relativas y tablas de contingencia (`crosstab`).
- **¿Por qué?**: Necesitamos entender la distribución de la población (raza, género) y cómo se relaciona el uso de medicamentos (como la insulina) con el resultado final: el reingreso.

## 6. 📉 Visualización de Datos
**Técnicas aplicadas:**
* **Histogramas:** Para ver la distribución del tiempo de estancia.
* **Countplots Agrupados:** Para comparar el impacto de los tratamientos.
* **Scatter Plots (Dispersión):** Para buscar correlaciones entre edad y días de internación.
- **¿Por qué?**: La visualización es la herramienta de comunicación más potente. Permite identificar rápidamente que la mayoría de las hospitalizaciones son cortas y si existe una tendencia visual entre la edad del paciente y su probabilidad de reingresar.

---
**Estado del Proyecto:** Fase de Preprocesamiento y Análisis Exploratorio Completada.

---

# 🏁 Conclusiones y Hallazgos del Análisis

A partir del procesamiento de datos y las visualizaciones generadas, se consolidan los resultados clave sobre el comportamiento de los pacientes diabéticos, la efectividad de sus tratamientos y los factores que inciden en su hospitalización.


### **Pregunta:** ¿Cuáles son los principales factores que afectan el tiempo de hospitalización?
**Basado estrictamente en los gráficos:**
* **Edad:** El *Scatter Plot* (Dispersión) muestra que la edad (`age_numeric`) se distribuye a lo largo de diferentes tiempos de estancia, concentrándose la mayoría de los casos en estancias de 1 a 6 días.
* **Frecuencia General:** El *Histograma* de días de hospitalización muestra que el factor principal es la duración corta, con un pico máximo entre los 2 y 3 días, y una caída drástica después del día 7.

---

### **Pregunta:** ¿Qué tratamientos están asociados con mejores resultados clínicos?
**Basado estrictamente en los gráficos:**
* **Uso de Insulina:** El gráfico de barras de `insulin` vs `readmitted` muestra que los pacientes que tienen asignada una dosis "No" o "Steady" (estable) de insulina tienen una barra de "No Reingreso" significativamente más alta en comparación con las categorías de reingreso rápido (<30 días).

---

### **Pregunta:** ¿Cuáles son las características demográficas que más influyen?
**Basado estrictamente en los gráficos:**
* **Edad:** El gráfico de dispersión confirma que la edad es la variable demográfica principal utilizada para segmentar a los pacientes hospitalizados.
* **Estado de Reingreso:** El gráfico de `countplot` de la variable `readmitted` muestra que la mayoría de los pacientes registrados en el sistema no reingresan, independientemente de otras variables.

---

### **Pregunta:** ¿Qué relación existe entre el tipo de tratamiento y los reingresos hospitalarios?
**Basado estrictamente en los gráficos:**
* **Tratamiento con Insulina:** El gráfico comparativo muestra visualmente que la cantidad de pacientes que no reingresan es mayor en todos los niveles de tratamiento con insulina, pero la proporción de reingresos (>30 y <30 días) varía visualmente según si el paciente consume o no el medicamento, siendo la categoría "No" la que tiene el volumen más alto de pacientes totales.



