# 🧠 Predicción de Cancelaciones con Redes Neuronales Fully Connected

Notebook: fullyconnected.ipynb

📄 Descripción General

Este notebook implementa un flujo completo de Machine Learning con redes neuronales multicapa (MLP) para predecir cancelaciones y comportamiento de clientes en un dataset de reservas hoteleras. Incluye preprocesamiento, exploración, construcción de modelos, regularización y evaluación avanzada.

📂 Contenidos del Notebook

1️⃣ Carga y limpieza de datos

- Importación del dataset de reservas.
- Identificación y tratamiento de valores faltantes.
- Preparación de variables numéricas y categóricas.

2️⃣ Análisis exploratorio

- Estadísticos descriptivos.
- Visualizaciones relevantes.
- Identificación del objetivo: cancelación o abandono del cliente.

3️⃣ Entrenamiento de modelos Fully Connected

- Implementación de dos redes neuronales multicapa (MLP).
- Comparación de arquitecturas y métricas.
- Entrenamiento con diferentes hiperparámetros.
- Evaluación del rendimiento (accuracy > 75%).

4️⃣ Regularización y optimización

- Modelo con Dropout, inicializaciones y optimizadores.
- Uso de GridSearchCV para buscar hiperparámetros óptimos.
- Evaluación con ROC y AUC.

5️⃣ Predicciones finales

- Aplicación del mejor modelo al dataset original.
- Comentarios sobre el rendimiento y conclusiones.

🛠️ Tecnologías Utilizadas

- Python 3
- NumPy, Pandas
- Matplotlib, Seaborn
- scikit-learn
- TensorFlow / Keras

▶️ Cómo Ejecutar el Notebook
1. Clonar el repositorio:

- git clone <URL-de-tu-repositorio>
- cd <carpeta>

2. Instalar dependencias:

- pip install -r requirements.txt

3. Ejecutar el notebook:

- jupyter notebook fullyconnected.ipynb

🎯 Objetivo del Proyecto

El propósito del notebook es explorar cómo las redes neuronales Feedforward pueden aprender patrones de comportamiento en clientes hoteleros y predecir cancelaciones de forma eficaz usando regularización y búsqueda de hiperparámetros.

📬 Contacto

Proyecto desarrollado por Héctor Rubilar Valenzuela.
