# Challeng-Analisis

📊 Telecom X – Análisis de Evasión de Clientes (Churn)
📌 Descripción del Proyecto

Este proyecto tiene como objetivo analizar la evasión de clientes (Churn) en la empresa Telecom X, utilizando técnicas de ETL (Extract, Transform, Load) y Análisis Exploratorio de Datos (EDA) con Python.

La empresa presenta una alta tasa de cancelaciones y necesita comprender los factores que influyen en la pérdida de clientes, con el fin de desarrollar futuras estrategias de retención y modelos predictivos.

🎯 Objetivo

Identificar patrones, tendencias y variables clave asociadas a la evasión de clientes, proporcionando insights estratégicos que apoyen la toma de decisiones del equipo de Data Science.

🧠 Alcance del Proyecto

Extracción de datos desde un archivo JSON alojado en GitHub

Limpieza y transformación de datos

Preparación de un dataset final para análisis

Análisis exploratorio de datos (EDA)

Visualización de resultados

Generación de conclusiones orientadas al negocio

🗂️ Estructura del Proyecto
📁 TelecomX-Churn-Analysis
│
├── 📓 TelecomX_LATAM.ipynb        # Notebook principal del análisis
├── 📄 TelecomX_Data.json          # Datos originales (fuente)
├── 📄 TelecomX_churn_limpio.csv   # Dataset procesado (ETL)
├── 📘 TelecomX_diccionario.md     # Diccionario de datos
└── 📄 README.md                   # Documentación del proyecto

🔁 Metodología (ETL)
1️⃣ Extract (Extracción)

Los datos fueron obtenidos desde un archivo JSON alojado en un repositorio de GitHub, utilizando un enlace RAW y la librería requests, simulando el consumo de una API.

2️⃣ Transform (Transformación)

Normalización de estructuras JSON anidadas

Limpieza de valores nulos

Conversión de tipos de datos

Preparación de la variable objetivo (Churn)

Renombrado de columnas para mayor claridad

3️⃣ Load (Carga)

El dataset final fue almacenado en formato CSV, quedando listo para análisis y visualización.

📊 Análisis Exploratorio de Datos (EDA)

Durante el EDA se analizaron variables clave como:

Tipo de contrato

Antigüedad del cliente (tenure)

Cargos mensuales y totales

Servicios adicionales

Métodos de pago

Se utilizaron estadísticas descriptivas y visualizaciones para identificar relaciones entre estas variables y la evasión de clientes.

📈 Herramientas y Tecnologías Utilizadas

Python

Pandas

Requests

Matplotlib

Seaborn

Jupyter Notebook

🔍 Principales Insights

Los clientes con contrato mensual presentan una mayor tasa de evasión.

La evasión es más frecuente en clientes con baja antigüedad.

Cargos mensuales elevados están asociados a un mayor churn.

Servicios como seguridad en línea y soporte técnico reducen la probabilidad de cancelación.

🧾 Conclusiones

El análisis permitió identificar factores determinantes en la evasión de clientes de Telecom X.
Estos hallazgos constituyen una base sólida para el desarrollo de modelos predictivos de churn y el diseño de estrategias de retención de clientes.
