# 🛡️ Sure Tomorrow: Machine Learning & Data Privacy Solutions

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Latest-orange.svg)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Descripción del Proyecto
Este proyecto fue desarrollado para la compañía de seguros **Sure Tomorrow**. El objetivo principal es implementar modelos de Machine Learning para optimizar estrategias de marketing y predicción de riesgos, integrando un protocolo de **protección de datos personales** mediante técnicas de ofuscación matricial.

El desafío principal reside en proteger la información sensible de los clientes sin degradar la precisión de los modelos predictivos.

## 🎯 Objetivos de Negocio
1.  **Segmentación Inteligente (k-NN):** Identificar perfiles de clientes similares para optimizar la conversión de campañas de marketing.
2.  **Clasificación de Beneficios:** Predecir la probabilidad de que un nuevo cliente solicite una prestación de seguro, superando el rendimiento de un modelo base (dummy).
3.  **Modelado de Regresión:** Estimar la cantidad de beneficios esperados por asegurado.
4.  **Data Masking (Ofuscación):** Desarrollar un algoritmo de protección de datos basado en transformaciones lineales para garantizar el cumplimiento de normativas de privacidad.

## 🛠️ Stack Tecnológico
* **Análisis de Datos:** `Pandas`, `NumPy`
* **Visualización:** `Matplotlib`, `Seaborn`
* **Machine Learning:** `Scikit-learn` (k-Nearest Neighbors, Linear Regression)
* **Matemáticas:** Álgebra Lineal (Inversión de matrices, Transformaciones lineales)

## 📊 Metodología y Resultados

### 1. El Impacto del Escalado en k-NN
Se demostró que sin un escalado adecuado (`MaxAbsScaler`), variables como el **Salario** dominaban el cálculo de distancias sobre la **Edad** o el **Género**. Tras el escalado, la precisión en la búsqueda de clientes similares aumentó significativamente.

### 2. Ofuscación de Datos (Privacidad)
Se implementó una técnica donde los datos originales $X$ se transforman en $X'$ mediante una matriz invertible $P$:
$$X' = X \times P$$
**Resultado:** Se probó matemáticamente que el Error Cuadrático Medio (RMSE) de la Regresión Lineal permanece inalterado, permitiendo entrenar modelos sobre datos protegidos con la misma efectividad que sobre datos en bruto.

## 📂 Estructura del Repositorio
* `/data`: Dataset de seguros (anonimizado).
* `/notebooks`: Jupyter Notebook con el análisis completo y pruebas matemáticas.
* `requirements.txt`: Dependencias necesarias para replicar el entorno.

## 🚀 Instalación y Uso
1. Clona el repositorio:
   ```bash
   git clone [https://github.com/joseariasduran/Sure-Tomorrow-Insurance-ML.git](https://github.com/joseariasduran/Sure-Tomorrow-Insurance-ML.git)
