# 💳 Predicción de Incumplimiento de Pagos de Tarjeta de Crédito (TDSP)

![R](https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white)
![RStudio](https://img.shields.io/badge/RStudio-75AADB?style=for-the-badge&logo=RStudio&logoColor=white)
![Methodology](https://img.shields.io/badge/Metodolog%C3%ADa-TDSP-2ea44f?style=for-the-badge)

Este proyecto aplica la metodología **Team Data Science Process (TDSP)** de Microsoft para estructurar un problema de clasificación supervisada en riesgo crediticio. A partir de variables demográficas, financieras e históricas de pago de **30,000 clientes** (*Default of Credit Card Clients*), se entrenan y comparan tres modelos en R para predecir la probabilidad de incumplimiento en el siguiente mes.

## 🎯 Objetivos del Proyecto
* **Comprensión del Negocio:** Definir criterios de éxito orientados a la detección de clientes con riesgo de impago, priorizando métricas como **Recall**, **F1-score** y **ROC-AUC** debido al desequilibrio de clases (77.88% no incumplimiento vs. 22.12% incumplimiento).
* **Preparación de Datos:** Limpieza de encabezados, eliminación del identificador `ID`, conversión de la variable objetivo a factor y división estratificada (**80% entrenamiento / 20% prueba**).
* **Modelado y Comparación:** Entrenar y evaluar **Regresión Logística**, **Árbol de Decisión** y **Random Forest** (100 árboles) sobre 6,000 registros de prueba.
* **Propuesta de Implementación:** Plantear un flujo de apoyo analítico para decisiones preventivas de crédito.

## 📊 Comparación de Modelos (Conjunto de Prueba)

| Modelo | Accuracy | Precision | Recall | F1-score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Regresión Logística** | 0.8077 | **0.6868** | 0.2396 | 0.3553 | 0.7076 |
| **Árbol de Decisión** | 0.8163 | 0.6543 | **0.3595** | **0.4640** | 0.7450 |
| **Random Forest (100 árboles)** | **0.8172** | 0.6652 | 0.3489 | 0.4577 | **0.7733** |

## 💡 Hallazgos Clave y Próximos Pasos
* **Mejor desempeño global:** **Random Forest** obtuvo la mayor *Accuracy* (81.72%) y el mejor *ROC-AUC* (0.7733), demostrando la mayor capacidad de discriminación general.
* **Detección de casos positivos:** El **Árbol de Decisión** logró el *Recall* más alto (35.95%), detectando ligeramente más casos reales de incumplimiento que Random Forest (34.89%, equivalente a 463 de 1,327 casos reales).
* **Mejoras recomendadas:** Antes de una implementación operativa, se recomienda aplicar **ajuste de umbral de decisión** y **técnicas de balanceo de clases** para incrementar la detección de la clase minoritaria.

## 🛠️ Tecnologías Utilizadas
* **Lenguaje:** R / RStudio
* **Enfoque:** Clasificación supervisada (Regresión Logística, Árbol de Decisión, Random Forest)
* **Metodología:** Team Data Science Process (TDSP)
