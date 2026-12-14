# Detección de anomalías en clientes de un gimnasio
 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/escastel/gym_anomaly_detection/blob/main/gym_anomaly_detection.ipynb)
 
Ejercicio de detección de anomalías (outliers) con **Local Outlier Factor (LOF)** de Scikit-learn.
 
## Objetivo
 
A partir de la **altura** y el **peso** de los clientes de un gimnasio, detectar a quienes se salen de lo normal para ofrecerles planes personalizados:
 
- **Peso alto para su altura** → entrenamiento aeróbico y dieta hipocalórica.
- **Peso bajo para su altura** → entrenamiento de fuerza y dieta alta en carbohidratos.
 
## Datos
 
Archivo `gym_customers.csv` con 129 clientes y las columnas:
 
| Columna     | Descripción              |
|-------------|--------------------------|
| `id`        | Identificador del cliente |
| `full_name` | Nombre completo          |
| `height`    | Altura (cm)              |
| `weight`    | Peso (kg)                |
 
## Qué se hace en el notebook
 
1. Carga y exploración de los datos.
2. Gráfica de dispersión de altura frente a peso.
3. Entrenamiento del modelo `LocalOutlierFactor(n_neighbors=20)`.
4. Listado de los outliers detectados y porcentaje sobre el total.
5. Gráficas de inliers y outliers, con el nombre, la altura y el peso de cada outlier.
6. Gráficas extra: tarta de inliers y outliers, distribución del peso y puntuación de anomalía del LOF.
 
## Resultados
 
El modelo detecta **6 clientes anómalos (4,65 %)** de un total de 129.
 
## Tecnologías
 
- Python
- pandas
- matplotlib
- scikit-learn
- Google Colab
 
## Cómo ejecutarlo
 
1. Abre el notebook en Colab con el botón de arriba.
2. Sube `gym_customers.csv` a tu Google Drive.
3. Cambia la ruta del archivo en la celda de carga de datos para que apunte a donde lo has guardado.
4. Ejecuta todas las celdas.
 
