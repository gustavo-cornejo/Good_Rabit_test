
## Archivos requeridos

Para ejecutar el notebook se deben tener los siguientes archivos CSV en el **mismo directorio**:

| Archivo | Descripción |
|---|---|
| `analysts.csv` | Información de los analistas (capacidad, costo, habilidades) |
| `analyst_availability.csv` | Disponibilidad diaria de cada analista |
| `weekly_instance_medium.csv` | Tareas de la instancia mediana |
| `weekly_instance_large.csv` | Tareas de la instancia grande |
| `eligibility_medium.csv` | Pares elegibles (tarea, analista) para la instancia mediana |
| `eligibility_large.csv` | Pares elegibles (tarea, analista) para la instancia grande |

---

## Dependencias

```bash
pip install numpy pandas seaborn matplotlib scikit-learn imbalanced-learn pulp
```

```python
import numpy as np
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

from difflib import get_close_matches
from sklearn.model_selection import train_test_split, cross_val_score, StratifiedKFold
from sklearn.compose import ColumnTransformer
from sklearn.preprocessing import StandardScaler, OrdinalEncoder, OneHotEncoder
from imblearn.ensemble import BalancedRandomForestClassifier
from sklearn.metrics import (
    classification_report, roc_auc_score, average_precision_score,
    precision_recall_curve, RocCurveDisplay, PrecisionRecallDisplay,
    ConfusionMatrixDisplay, f1_score,
)
from imblearn.pipeline import Pipeline as ImbPipeline
from imblearn.over_sampling import SMOTE
import time
import pulp
```

---

## Ejecución

Abrir y ejecutar el notebook de forma secuencial:

```bash
jupyter notebook solucion.ipynb
```