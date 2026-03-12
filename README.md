# 🛒 Predicción Inteligente de Gasto en E-commerce

Un modelo de Machine Learning supervisado para predecir el monto exacto de compra de los clientes, diseñado para ayudar a optimizar campañas de marketing y estrategias de retención.

## 🎯 Objetivo del Proyecto
El departamento comercial necesita estimar cuánto gastará un usuario basándose en su perfil demográfico (edad, ingresos) y su comportamiento de navegación (tiempo en sitio, páginas visitadas, dispositivo). Este proyecto construye, evalúa y optimiza distintos modelos regresivos para entregar predicciones confiables.

## 🛠️ Tecnologías y Librerías
* **Lenguaje:** Python
* **Manipulación y Análisis:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (Regresión Lineal, Ridge, Lasso, Gradient Boosting)
* **Visualización:** Matplotlib, Seaborn

## 📊 Resultados y Conclusiones
Se entrenaron y compararon múltiples algoritmos garantizando su estabilidad mediante validación cruzada (K-Folds). 

* **Modelo Seleccionado:** Regresión Lineal.
* **Métricas Finales:** MAE de ~$25.73 y un R² de ~0.62.
* **Por qué este modelo:** Aunque algoritmos más complejos como Gradient Boosting mostraron un rendimiento similar, se eligió la Regresión Lineal por su alta interpretabilidad para los equipos de negocio y su simplicidad computacional.

**Hallazgos clave para el negocio:** Las variables que más impulsan el gasto final son el **Tiempo en el Sitio** y el **Ingreso Anual**.

## ⚙️ Estructura del Pipeline
El código sigue un flujo de trabajo profesional para evitar sesgos y errores comunes:
1. **Preprocesamiento:** Limpieza de datos, imputación de nulos (mediana/moda) y tratamiento de outliers.
2. **Transformación:** Aplicación de *One-Hot Encoding* para categorías y *StandardScaler* para los números (aplicado post-división para evitar fuga de datos).
3. **Modelado y Optimización:** Desde algoritmos base (Lineal, Polinomial) hasta modelos con penalización (Ridge/Lasso) y ensambles (Gradient Boosting).
4. **Evaluación:** Comparativa estricta usando MAE, MSE, RMSE y R², junto con análisis visual de residuos.

## 🚀 Cómo ejecutar este proyecto
1. Clona este repositorio en tu máquina local.
2. Asegúrate de tener instaladas las dependencias:
   ```bash
   pip install pandas scikit-learn matplotlib seaborn