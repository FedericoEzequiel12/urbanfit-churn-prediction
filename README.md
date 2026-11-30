# UrbanFit — Predicción de abandono de socios

**Trabajo Práctico Integrador — Implementación de modelos de aprendizaje automático (UBA, 2026).**

UrbanFit es una cadena ficticia de gimnasios. El proyecto analiza el riesgo de cancelación de membresías (`Churn_Status`: 0 = permanece; 1 = abandona) para apoyar la priorización de acciones de retención.

## Estado del repositorio

Este paquete inicial contiene la exportación Python del notebook V2 del grupo, el script ejecutable `scripts/predecir_lote.py` recuperado del bloque comentado y la documentación. **NO contiene todavía el artefacto real entrenado `urbanfit_pipeline_v1.pkl`, ni resultados reales de producción ni el notebook `.ipynb` original.** Se deben incorporar desde Colab antes de declarar la entrega completa.
29-11
El repositorio contiene el modelo XGBoost entrenado (models/urbanfit_pipeline_v1.pkl, versión v1), el script independiente de predicción por lotes (scripts/predecir_lote.py), la documentación y las dependencias de ejecución.

Se realizó una prueba funcional en un entorno nuevo de Google Colab con Python 3.13.18, descargando el proyecto desde GitHub y ejecutando el modelo sin volver a entrenarlo. La prueba produjo correctamente 10 predicciones y 10 registros de bitácora.

La prueba confirma el funcionamiento del flujo batch utilizado, aunque no reemplaza las verificaciones de compatibilidad en otros entornos ni la comparación con las predicciones del notebook original.

29-11
El repositorio contiene el modelo XGBoost entrenado (`models/urbanfit_pipeline_v1.pkl`, versión v1), el script independiente de predicción por lotes (`scripts/predecir_lote.py`), el notebook del proyecto y los archivos de dependencias.

Se realizó una prueba funcional en Google Colab con Python 3.13.18, descargando el repositorio desde GitHub y ejecutando el modelo sin volver a entrenarlo. Se generaron correctamente 10 predicciones y 10 registros de bitácora, disponibles en la carpeta `outputs/`.

Las versiones del entorno de ejecución probado están documentadas en `requirements.txt`. Queda pendiente confirmar su coincidencia con el entorno original de entrenamiento y completar los controles finales de reproducibilidad.

## Datos

Fuente: [Gym Churn Prediction Dataset (Dirty Version) — Kaggle](https://www.kaggle.com/datasets/mlnexus/gym-churn-prediction-dataset-dirty-version). Véase `data/README.md` para descargarlo. Verificar licencia y aprobación docente. No subir datos con identificadores personales reales.

## Estructura

- `notebooks/urbanfit_integrador_v2_exportado.py`: exportación del Colab V2 recibido (incluye fragmentos específicos de notebook y no se ejecuta directamente con `python`).
- `scripts/predecir_lote.py`: predicción batch sin Colab.
- `models/`: colocar aquí `urbanfit_pipeline_v1.pkl` (no incluido).
- `data/`: documentación de la fuente y entradas de prueba.
- `outputs/`: resultados y bitácoras generados.
- `requirements.txt`: dependencias de ejecución; revisar y fijar versiones exactas contra las del entrenamiento.
- `requirements-desarrollo.txt`: librerías adicionales empleadas en desarrollo/EDA.

## Requisitos e instalación

El Colab usado por el grupo reportó **Python 3.13.18**, pero las versiones efectivas de todas las dependencias de la última ejecución no fueron entregadas. **Los rangos de `requirements.txt` son provisionales, no un lockfile probado con el modelo real.** Probar con la misma versión de Python y fijar versiones tras validar.

```bash
python --version
python -m venv .venv
# Windows PowerShell:
.venv\Scripts\Activate.ps1
# Linux/macOS:
# source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip check
```

## Recuperar artefactos desde Google Colab

En el notebook V2, luego de entrenar, se genera `urbanfit_pipeline_v1.pkl` (pipeline de preparación + XGBoost). Descargarlo y colocarlo en `models/`. El modelo usa serialización con `cloudpickle`: **cargar únicamente artefactos de origen confiable**. Es preferible versionar un enlace/artefacto verificable o publicar el modelo en una release si el equipo acuerda excluirlo del historial de Git. La versión V2 exportada muestra el bloque `%%writefile predecir_lote.py` comentado porque es una exportación de Colab; el script independiente ya fue recuperado en este paquete.

Descargar del Colab también el notebook original `.ipynb` (Archivo → Descargar → Descargar .ipynb) para incluirlo dentro de `notebooks/`. Los ejemplos `entrada_prueba.csv`, `predicciones_prueba.csv`, `bitacora_prueba.jsonl`, `entrada_produccion.csv`, `predicciones_produccion.csv` y `bitacora_produccion.jsonl` deben generarse o descargar de una ejecución verificada. No están incluidos en este paquete.

## Uso: predicciones por lotes

Crear un CSV de entradas con `id_caso` completo y único y **exactamente los predictores crudos requeridos** por el modelo. Para el primer test, usar `entrada_prueba.csv` generado en Colab; no usar `Churn_Status` como predictor. Desde la raíz:

```bash
python scripts/predecir_lote.py --modelo models/urbanfit_pipeline_v1.pkl --entrada data/entrada_prueba.csv --salida outputs/predicciones.csv --bitacora outputs/bitacora.jsonl
```

El CSV de salida contiene `id_caso`, `probabilidad_abandono`, `prediccion` y `version_modelo`. La bitácora JSONL agrega `fecha_hora_utc`, `tiempo_ms` y `resumen_entrada` (cantidad de predictores, faltantes y tipo de membresía). El script exige que el modelo real se haya cargado correctamente y que sus nombres de variables coincidan con los campos de entrada.

## Evaluación y monitoreo

El notebook V2 contiene comparaciones de línea base, XGBoost y Regresión Logística, evaluación sobre un lote reservado y análisis de desvíos. Para verificar el despliegue fuera de Colab, comparar las predicciones del script con las realizadas en el notebook sobre las mismas filas. Una vez verificadas, anexar muestras de predicciones y bitácora **sin datos privados**.

## Reproducibilidad y controles antes de entregar

- [ ] Confirmar aprobación docente y condiciones de uso del dataset.
- [ ] Añadir el `.ipynb` original de la versión final.
- [ ] Colocar o publicar el pipeline real `urbanfit_pipeline_v1.pkl` versión v1; verificar acceso al artefacto.
- [ ] Fijar versiones exactas de Python y dependencias del ambiente que serializó el modelo.
- [ ] Ejecutar el script batch en un entorno limpio con el artefacto real.
- [ ] Comparar clases y probabilidades con la ejecución de Colab.
- [ ] Adjuntar ejemplo real anonimizado de la entrada, salida y bitácora, según acuerdo del grupo.
- [ ] Validar la documentación y comandos desde otra computadora.

## Prueba de despliegue independiente 29-11

**Entorno utilizado:** Google Colab, Python 3.13.18.

**Procedimiento:** descarga del repositorio desde GitHub, instalación de dependencias mediante `requirements.txt`, verificación con `pip check` y ejecución independiente del script de predicción por lotes.

**Modelo:** `models/urbanfit_pipeline_v1.pkl` (XGBoost, versión v1).

**Resultados verificados:**
- 10 casos procesados.
- 10 predicciones generadas correctamente.
- 10 registros JSONL de bitácora.
- Probabilidades de abandono y clasificaciones binarias generadas.
- Registro de fecha y hora, tiempo de ejecución y resumen de entrada.

**Comando ejecutado:**

```bash
python scripts/predecir_lote.py \
  --modelo models/urbanfit_pipeline_v1.pkl \
  --entrada entrada_prueba.csv \
  --salida predicciones_prueba.csv \
  --bitacora bitacora_prueba.jsonl
```

**Resultado:** prueba funcional satisfactoria del despliegue por lotes, sin necesidad de volver a entrenar el modelo.


## Equipo

Trabajo grupal de la Maestría en Gestión y Análisis de Datos en Organizaciones, UBA. Completar integrantes y URL definitiva del repositorio.
