# Regresión Lineal - Machine Learning

Proyecto educativo de Machine Learning que implementa un modelo de **regresión lineal** para predecir valores basándose en relaciones lineales entre variables.

## Descripción

Este proyecto utiliza **scikit-learn** para entrenar un modelo de regresión lineal que aprende la relación entre una variable independiente (x) y una variable dependiente (y) a partir de un conjunto de datos.

### Características principales:
- Carga de datos desde archivos CSV
- Entrenamiento de modelo de regresión lineal
- Predicciones sobre datos de entrada
- Evaluación del modelo usando métricas de error:
  - **Mean Squared Error (MSE)** - Error cuadrático medio
  - **Root Mean Squared Error (RMSE)** - Raíz del error cuadrático medio

## Requisitos

Para ejecutar este proyecto necesitas tener instaladas las siguientes dependencias de Python:

```bash
pip install -r requirements.txt
```

### Dependencias principales:
- **pandas**: Manipulación y análisis de datos
- **scikit-learn**: Bibliotecas de Machine Learning
- **numpy**: Computación numérica
- **jupyter**: Entorno interactivo para notebooks
- **ipykernel**: Kernel de Python para Jupyter

## Estructura del proyecto

```
.
├── main.ipynb          # Notebook principal con el modelo de regresión lineal
├── main2.ipynb         # Notebook adicional (experimentos)
├── dataset.csv         # Dataset con variables x e y
├── Housing.csv         # Dataset alternativo
├── requirements.txt    # Dependencias del proyecto
└── README.md          # Este archivo
```

## Cómo usar

### 1. Instalar las dependencias
```bash
pip install -r requirements.txt
```

### 2. Ejecutar el notebook
```bash
jupyter notebook main.ipynb
```

### 3. Seguir los pasos en el notebook:
1. Importar y cargar los datos
2. Entrenar el modelo de regresión lineal
3. Realizar predicciones
4. Evaluar el desempeño del modelo

## Resultados

El modelo genera predicciones y calcula métricas de error para evaluar su precisión:
- Compara los valores predichos con los valores reales
- Calcula MSE y RMSE para medir la calidad de las predicciones

## Tecnologías utilizadas

- **Python 3.x**
- **pandas** - Análisis de datos
- **scikit-learn** - Machine Learning
- **Jupyter** - Notebooks interactivos
- **numpy** - Cálculos numéricos

## Autor

Javier Nicolás Martínez

## Licencia

Proyecto educativo
