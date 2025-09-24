# 📊 Predicción de Salarios con Machine Learning

Este proyecto fue desarrollado por **Juliana Escobar** y analiza un dataset de Kaggle sobre **salarios según país, profesión y características demográficas**.  
El objetivo principal es explorar los datos, entender qué factores influyen en el salario y entrenar un modelo de **Machine Learning** que permita hacer predicciones para perfiles nuevos.


## 📁 Estructura del Proyecto

📁 salary-prediction-ml  
├── 📊 data/ → Contiene el archivo salarios.xlsx  
├── 📒 notebooks/ → Notebook con el análisis EDA y modelo ML  
├── 📈 images/ → Gráficos generados durante el análisis  
├── 📄 storytelling/ → Storytelling en PDF con Power BI  
├── README.md  
└── requirements.txt

## 🧠 Metodología

1. **Exploración de Datos (EDA)**  
   - Limpieza de datos  
   - Visualización de variables  
   - Análisis de correlaciones

2. **Modelado Predictivo**  
   - Modelos utilizados: `Linear Regression`, `Random Forest`, `XGBoost`  
   - Selección de variables relevantes

3. **Evaluación del Modelo**  
   - Métricas: MAE, RMSE, R²  
   - Comparación de modelos

---

## 📌 Principales Hallazgos

- Las variables más influyentes en el salario fueron: `Nivel educativo`, `Años de experiencia`.
- El modelo que se utilizo fue `RandomForest` con un R² de 0.98.
- Se observaron diferencias salariales significativas entre regiones y razas

---

## 🚀 Cómo usar este proyecto

1. Clona el repositorio:
   ```bash
   git clone https://github.com/juliescobar109-spec/salary-prediction-ml.git
