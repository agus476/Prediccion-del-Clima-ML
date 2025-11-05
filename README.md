# 🌦 Predicción del Clima con Machine Learning

Este proyecto utiliza **Machine Learning** para predecir condiciones climáticas (como temperatura o humedad) a partir de datos meteorológicos obtenidos de una API.  
Está desarrollado en **Python** y **Google Colab**, con un enfoque educativo y profesional, mostrando el proceso completo de análisis, entrenamiento y evaluación de un modelo de regresión lineal.

---

## 🎯 Objetivo del proyecto

El objetivo principal es demostrar cómo construir un flujo de trabajo completo de **machine learning aplicado a datos reales**:

1. Obtención de datos desde una API pública (OpenWeather).  
2. Limpieza y estructuración de los datos en **pandas**.  
3. Normalización de variables con **StandardScaler**.  
4. Entrenamiento de un modelo de **Regresión Lineal** usando **scikit-learn**.  
5. Evaluación del rendimiento con métricas estadísticas.  
6. Visualización de resultados de forma interactiva con **Plotly**.

---

## 🧠 Tecnologías utilizadas

| Área | Herramienta / Librería |
|------|------------------------|
| Lenguaje | Python 3 |
| Entorno | Google Colab |
| Data Analysis | pandas, numpy |
| Machine Learning | scikit-learn |
| Visualización | plotly |
| API Requests | requests |

---

## 🚀 Cómo ejecutarlo

### En Google Colab
Podés abrir el notebook directamente haciendo clic aquí:  

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1qO4D4CHWnXHbc70gzmYH7_fY6TaQjnes?usp=sharing)

1. Subí tu archivo `.ipynb` o ejecutá el enlace anterior.  
2. En la primera celda, reemplazá `"COLOQUE_SU_API_KEY_AQUI"` con tu API Key de OpenWeather.  
3. Ejecutá las celdas secuencialmente.
---

## 🔑 Configuración rápida

```python
# --- Configuración de la API Key ---
api_key = "COLOQUE_SU_API_KEY_AQUI"