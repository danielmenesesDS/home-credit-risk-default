# Home Credit Risk — Default Probability Modeling

Proyecto de analítica de riesgo crediticio y clasificación binaria para estimar la probabilidad de dificultades de pago de solicitantes de crédito.

## Objetivo

Construir y evaluar modelos de machine learning para predecir `TARGET`, donde `1` representa dificultades de pago y `0` representa ausencia de dificultades de pago. La métrica principal de evaluación es ROC-AUC.

## Estructura del repositorio

```text
home-credit-risk-default/
├── data/
│   └── raw/
│       ├── train.csv
│       ├── test.csv
│       └── sample_submission.csv
├── notebooks/
│   └── Home_Credit_Risk.ipynb
├── output/
├── reports/
│   ├── figures/
│   └── README.md
├── .gitignore
├── README.md
└── requirements.txt
```

## Contenido del notebook

El notebook documenta el flujo de trabajo: carga e inspección de datos, análisis exploratorio y visualización, preparación de variables, creación de características, entrenamiento de modelos, validación y comparación de rendimiento, generación de probabilidades y exportación del archivo de predicciones.

## Cómo ejecutar

1. Clona o descarga este repositorio.
2. Instala las dependencias indicadas en `requirements.txt`.
3. Abre `notebooks/Home_Credit_Risk.ipynb` en Jupyter o Google Colab.
4. Ejecuta las celdas en orden. El notebook busca los archivos CSV dentro de `data/raw/`.
5. El archivo de predicciones se guarda en `output/submission.csv`.

### Instalación

```bash
pip install -r requirements.txt
```

## Datos

Los CSV incluidos corresponden a los archivos de entrenamiento, prueba y plantilla de envío utilizados en este proyecto. Conserva sus nombres y ubicación para que las rutas relativas del notebook funcionen correctamente.

## Tecnologías

- Python
- pandas y NumPy
- Matplotlib y Seaborn
- scikit-learn
- LightGBM
- XGBoost
- Jupyter Notebook

## Nota

Los resultados dependen de la partición de datos, las características y los parámetros definidos en el notebook. Las métricas reportadas deben interpretarse según el esquema de validación utilizado.

## Interactive Prediction Dashboard

The dashboard allows users to simulate credit applications
and obtain an estimated probability of payment difficulties.

![Home Credit Risk Dashboard](reports/figures/home_credit_risk_dashboard.png)
