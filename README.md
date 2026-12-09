# Predicción de la demora en denuncias del OPS3 de INDECOPI con Machine Learning distribuido

Proyecto final del curso **Cómputo Distribuido y Paralelo** (UPAO, Ms. Elías Santa Cruz).

## Objetivo

Predecir qué denuncias de protección al consumidor del OPS3 de INDECOPI excederán el plazo de resolución de 30 días hábiles, mediante un modelo de Machine Learning distribuido con Apache Spark (PySpark).

## Datos

Fuente: Plataforma Nacional de Datos Abiertos del Perú (licencia ODC-BY).

| Archivo | Dataset | Filas |
|---|---|---|
| `data/INDECOPI_OPS3_ExpedientesPresentados_2015.xls` | [INDECOPI]-[OPS3] Expedientes Presentados | 2,042 |
| `data/INDECOPI_OPS3_ExpedientesPresentados_2016.xls` | [INDECOPI]-[OPS3] Expedientes Presentados | 2,127 |
| `data/INDECOPI_OPS3_ExpedientesResueltos_2015.xls` | [INDECOPI]-[OPS3] Expedientes Resueltos | 2,042 |
| `data/INDECOPI_OPS3_ExpedientesResueltos_2016.xls` | [INDECOPI]-[OPS3] Expedientes Resueltos | 2,127 |

- Presentados: https://www.datosabiertos.gob.pe/dataset/indecopi-ops3-expedientes-presentados
- Resueltos: https://www.datosabiertos.gob.pe/dataset/indecopi-ops3-expedientes-resueltos

## Estructura

```
├── README.md
├── OPS3_Avance1_Kaggle.ipynb   # Avance 1: carga, unión y primer análisis (Fig. 1 a 11)
├── OPS3_Avance2_Kaggle.ipynb   # Avance 2: selección, tratamiento, modelos y rendimiento (Fig. 12 a 23)
├── Informe_Final_INDECOPI_OPS3.docx   # informe final
└── data/                       # los 4 archivos originales de INDECOPI
```

## Temas del curso aplicados

- **Semana 3 – Algoritmos paralelos y técnicas de paralelización:** join distribuido, MapReduce con RDD, particiones.
- **Semana 11 – Machine Learning distribuido:** Regresión Logística y Random Forest con Spark MLlib.
- **Semana 14 – Monitoreo y gestión del rendimiento:** tiempos por etapa, RDD vs DataFrame, particiones de shuffle, speedup con 1, 2 y 4 núcleos.

## Resultados principales

- El 67.1 % de las denuncias del OPS3 (2015–2016) se resolvió fuera del plazo de 30 días hábiles.
- Mejor modelo: Regresión Logística (accuracy 72.4 % frente a 70.9 % de la línea base; AUC 0.688). En el 20 % de denuncias de mayor riesgo, el 89.6 % realmente se demoró.
- Speedup del entrenamiento con 4 núcleos: 1.33 (fracción secuencial estimada de 66.6 %, Ley de Amdahl).

## Cómo ejecutar en Kaggle

1. En Kaggle: **Create → New Notebook → File → Import Notebook** y subir el notebook (primero el Avance 1, luego el Avance 2).
2. Panel derecho → **Session options** → activar **Internet** (la primera vez pide verificar el celular).
3. **Run All**. Los notebooks ya leen los datos desde este repositorio.

## Integrantes

| Código | Apellidos y nombres |
|---|---|
| | Ocampo Rivera, Dooren Andre |
| | |
| | |
| | |
| | |
| | |
