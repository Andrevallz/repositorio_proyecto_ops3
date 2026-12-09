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
├── OPS3_Avance1_Kaggle.ipynb   # Avance 1: carga, unión y primer análisis con PySpark
└── data/                       # los 4 archivos originales de INDECOPI
```

## Cómo ejecutar en Kaggle

1. En Kaggle: **Create → New Notebook → File → Import Notebook** y subir `OPS3_Avance1_Kaggle.ipynb`.
2. Panel derecho → **Session options** → activar **Internet** (la primera vez pide verificar el celular).
3. En la celda de configuración, cambiar `USUARIO` y `REPOSITORIO` por los de este repositorio.
4. **Run All**.

## Integrantes

| Código | Apellidos y nombres |
|---|---|
| | Ocampo Rivera, Dooren Andre |
| | |
| | |
| | |
| | |
| | |
