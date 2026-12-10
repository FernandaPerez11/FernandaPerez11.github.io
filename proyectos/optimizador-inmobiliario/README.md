# Optimizador Inmobiliario: lógica de negocio y predicción de mercado

Trabajo práctico integrador de la materia **Desarrollo de Sistemas de IA** — Tecnicatura Superior en Ciencias de Datos e Inteligencia Artificial, IFTS N° 33 (Buenos Aires, 2026). Calificación: 9.

**Trabajo grupal:** Fernanda Perez, Nancy Riquelme, Nahuel Linares y Mercedes Sosa.

## Problema
Buscar una primera vivienda en la ciudad es difícil en un mercado complejo y desajustado. Propusimos un sistema que combina reglas de negocio y predicción para agilizar la búsqueda.

## Qué hace
- **Exploración y limpieza** de un dataset de publicaciones inmobiliarias (nulos, duplicados, outliers, tipos de datos).
- **Sistema experto** con marcos (frames) y redes semánticas: filtra por presupuesto, barrio y cantidad de ambientes, y ubica los resultados en un mapa (Folium). En la prueba con Barracas encontró 19 departamentos y ubicó 17 en el mapa.
- **K-Means**: agrupa las propiedades en 3 segmentos (económicas/compactas, rango medio, alta gama).
- **Predicción de precio**: Regresión Lineal (R² 0,479; RMSE USD 105.927) y Random Forest (R² 0,484; RMSE USD 105.462).

## Herramientas
Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Folium, Google Colab.

## Próximos pasos
Incorporar el barrio al modelo de precio para reducir el error.
