# 🧬 Advanced Telecom Analytics: Segmentation & Prediction Pipeline

![Python](https://img.shields.io/badge/Python-3.9%2B-blue?style=for-the-badge&logo=python&logoColor=white)
![Unsupervised Learning](https://img.shields.io/badge/Unsupervised-KMeans%20%26%20PCA-blueviolet?style=for-the-badge)
![Ensemble Learning](https://img.shields.io/badge/Ensemble-Gradient%20Boosting-orange?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Optimized-success?style=for-the-badge)

## 🧠 Business Context & Advanced Strategy

Mientras que la predicción tradicional de Churn es binaria (Se va / No se va), este proyecto eleva la estrategia de negocio utilizando un enfoque híbrido:

1.  **Segmentación de Clientes (Unsupervised):** Antes de predecir, entendemos la estructura natural de la base de clientes para personalizar estrategias.
2.  **Predicción de Alta Precisión (Supervised):** Implementación de modelos de ensamble (Gradient Boosting) optimizados para maximizar la detección de clientes en riesgo.

---

## 🔬 Arquitectura Técnica (The Hybrid Pipeline)

Este notebook (`telecom_x_2.ipynb`) ejecuta un flujo de trabajo de Data Science de alto nivel:

### 1. Aprendizaje No Supervisado (Customer Segmentation)
Para descubrir patrones ocultos sin etiquetas predefinidas:
* **Reducción de Dimensionalidad (PCA):** Aplicación de Principal Component Analysis para visualizar la estructura de datos en 2D.
* **Clustering (K-Means):** Agrupamiento de clientes basado en comportamiento.
    * *Validación:* Uso del **Método del Codo (Elbow Method)** y **Silhouette Score** para determinar matemáticamente el número óptimo de clusters (k).

### 2. Aprendizaje Supervisado (Churn Prediction)
Comparativa rigurosa de algoritmos para encontrar el mejor predictor:
* **Modelos Evaluados:** Logistic Regression vs. Random Forest vs. **Gradient Boosting**.
* **Optimización (Fine-Tuning):** Uso de **GridSearchCV** para la búsqueda exhaustiva de hiperparámetros óptimos (n_estimators, learning_rate, max_depth), evitando el uso de valores por defecto.

### 3. Evaluación del Modelo
* **Métricas:** Precision, Recall, F1-Score y Matriz de Confusión.
* **Resultados:** El modelo de **Gradient Boosting** demostró ser superior, capturando mejor la no-linealidad de los datos complejos de telecomunicaciones.

---

## 💡 Key Technical Insights

* **Poder del Ensamble:** Gradient Boosting superó a la Regresión Logística y al Random Forest base, demostrando que el aprendizaje secuencial (boosting) corrige mejor los errores de las instancias difíciles en este dataset.
* **Segmentación Efectiva:** El análisis de Silhouette confirmó que los clientes se separan claramente en grupos definidos por patrones de consumo (Minutos Totales vs Cargos), lo que permite crear campañas de retención específicas por cluster en lugar de una estrategia genérica.

---

## 🛠️ Stack Tecnológico

* **Core:** Python, Pandas, NumPy.
* **Unsupervised Learning:** Scikit-Learn (KMeans, PCA, Silhouette Score).
* **Supervised Learning:** Scikit-Learn (GradientBoostingClassifier, RandomForestClassifier, LogisticRegression).
* **Model Tuning:** GridSearchCV (Cross-Validation & Hyperparameter Optimization).
* **Viz:** Seaborn (Heatmaps, Pairplots), Matplotlib.

---

### 👤 Autor

**Stephany Marilyn Toribio Alvarado**
* *Data Scientist & Analyst*
* Expertise: Business Intelligence | Machine Learning | Strategic Planning
* [LinkedIn](https://www.linkedin.com/in/stephany-marilyn-toribio-alvarado-47080b303/) | [Portafolio](https://stephany-toribio.github.io/MWeb/)
