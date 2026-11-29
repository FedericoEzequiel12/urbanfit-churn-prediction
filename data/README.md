# Fuente de datos

El desarrollo utiliza el dataset **Gym Churn Prediction Dataset (Dirty Version)** publicado en Kaggle:

https://www.kaggle.com/datasets/mlnexus/gym-churn-prediction-dataset-dirty-version

En el notebook se obtiene con:

```python
import kagglehub
path = kagglehub.dataset_download("mlnexus/gym-churn-prediction-dataset-dirty-version")
```

Archivo usado: `gym_churn_prediction_dirty_dataset.csv`. La consigna permite publicar el modo de obtención en lugar del CSV. Verificar licencia y aprobación docente antes de la entrega.

**Datos de entrada batch:** un CSV con `id_caso` único y todas las variables predictoras **originales** del pipeline entrenado (sin `Churn_Status`, `Member_ID` ni `Name`). La función de limpieza del pipeline debe recibir las columnas originales, incluida `Membership_Type`. Para obtener un CSV de muestra real, ejecutar el bloque de generación de `entrada_prueba.csv` del notebook V2.
