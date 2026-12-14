# Detección de anomalías en clientes de gimnasio

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Reysanx/deteccion_de_anomalias_clientes_gimnasio/blob/main/ejercicio_deteccion_de_anomalias_clientes_gimnasio.ipynb)

Proyecto de análisis de datos que utiliza aprendizaje automático no supervisado para identificar perfiles de clientes cuya combinación de altura y peso difiere significativamente del patrón general del gimnasio.

El objetivo es facilitar la segmentación de clientes y apoyar la creación de planes personalizados de entrenamiento y alimentación.

> Este proyecto tiene fines educativos y las detecciones no constituyen recomendaciones médicas ni diagnósticos.

## Contenido

- [Descripción](#descripción)
- [Dataset](#dataset)
- [Metodología](#metodología)
- [Resultados](#resultados)
- [Tecnologías](#tecnologías)
- [Ejecución](#ejecución)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Posibles mejoras](#posibles-mejoras)

## Descripción

El cuaderno carga los datos de los clientes, representa la relación entre altura y peso y aplica el algoritmo **Local Outlier Factor (LOF)** para clasificar cada registro como:

- **Inlier (`1`)**: perfil coherente con la distribución general.
- **Outlier (`-1`)**: perfil anómalo respecto a sus vecinos.

Los resultados permiten distinguir visualmente los clientes normales de aquellos que podrían requerir una revisión o una recomendación más específica.

## Dataset

El archivo [`gym_customers.csv`](gym_customers.csv) contiene 129 registros y las siguientes columnas:

| Columna | Descripción |
|---|---|
| `id` | Identificador único del cliente |
| `full_name` | Nombre completo del cliente |
| `height` | Altura en centímetros |
| `weight` | Peso en kilogramos |

En el conjunto de datos, la altura oscila entre 155 y 190 cm y el peso entre 52 y 104 kg.

## Metodología

1. Se cargan los datos con **Pandas**.
2. Se seleccionan las variables `height` y `weight`.
3. Se visualiza su distribución mediante un gráfico de dispersión.
4. Se aplica `LocalOutlierFactor(n_neighbors=20, contamination=0.05)`.
5. Se añade al DataFrame una columna `outlier`:
   - `1`: cliente normal.
   - `-1`: anomalía detectada.
6. Se muestran y representan los clientes anómalos junto a los inliers.

## Resultados

El modelo identifica:

- **7 clientes atípicos**
- **122 clientes normales**
- **5.43 % de outliers** respecto del total

Las anomalías se muestran como cruces sobre el gráfico altura-peso, con sus nombres, alturas y pesos asociados.

## Tecnologías

- Python
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook / Google Colab

## Ejecución

### Google Colab

Abre el cuaderno con el botón **Open in Colab** disponible al inicio del notebook o en la sección superior de este README. Google Colab ya se encarga de cargar el entorno de Python.

Si ejecutas el cuaderno fuera de Colab, sustituye la ruta:

```python
df = pd.read_csv('/content/gym_customers.csv')
```

por la ruta local del archivo, por ejemplo:

```python
df = pd.read_csv('gym_customers.csv')
```

### Entorno local

```bash
git clone https://github.com/Reysanx/deteccion_de_anomalias_clientes_gimnasio.git
cd deteccion_de_anomalias_clientes_gimnasio
pip install pandas matplotlib scikit-learn notebook
jupyter notebook ejercicio_deteccion_de_anomalias_clientes_gimnasio.ipynb
```

## Estructura del proyecto

```text
.
├── gym_customers.csv
├── ejercicio_deteccion_de_anomalias_clientes_gimnasio.ipynb
└── README.md
```

## Posibles mejoras

- Normalizar las variables antes del entrenamiento.
- Ajustar el número de vecinos y la tasa de contaminación.
- Comparar LOF con Isolation Forest o DBSCAN.
- Incorporar índice de masa corporal u otras características relevantes.
- Exportar los resultados a un CSV.
- Crear una función reutilizable para nuevos clientes.