# 🐂 Análisis de Movimiento de Ganado en Argentina durante el 2018

## 📋 Descripción del Proyecto

Este proyecto consiste en un análisis exploratorio de datos (EDA) y modelado predictivo sobre el **movimiento de ganado en Argentina durante el año 2018**. El objetivo es entender los patrones de traslado de ganado (novillos, novillitos, etc.) entre provincias, identificar los principales focos de origen y destino, y analizar el volumen de cabezas movidas por tipo de productor.

El análisis busca proporcionar insights estratégicos sobre la logística ganadera nacional, identificando las provincias con mayor actividad y los flujos comerciales más relevantes.

## 🎯 Objetivo del Proyecto

Construir un pipeline de datos que permita:
*   Limpiar y transformar el dataset de movimientos ganaderos 2018.
*   Analizar los volúmenes de movimiento por tipo de animal (Novillo, Novillito, etc.).
*   Identificar las provincias de mayor origen y destino de ganado.
*   Clasificar productores (Pequeños, Medianos, Grandes) según volumen de movimiento.
*   Generar insights visuales para la toma de decisiones en el sector ganadero.

## 📄 Informe y Visualización

En este apartado se encuentra el análisis completo del proyecto, donde se detalla la metodología utilizada y las conclusiones obtenidas.

📄 **Ver Notebook Completo:** [Proyecto_Final_Durand_Camila_Ayelen.ipynb](Proyecto_Final_Durand_Camila_Ayelen.ipynb)

## 🚀 Exploración de Datos

El análisis se centra en las siguientes métricas clave:
*   📍 **Origen y Destino:** Principales provincias de origen y destino del ganado.
*   🐂 **Tipo de Ganado:** Distribución entre Novillos, Novillitos, Vacas, etc.
*   📊 **Volumen:** Cantidad de cabezas movidas por operación.
*   🏢 **Tipo de Productor:** Clasificación basada en el volumen de movimiento.

## 💡 Insights del Proyecto

El análisis permite:
*   Detectar las provincias con mayor actividad ganadera (Ej: Buenos Aires, Córdoba).
*   Identificar los flujos comerciales más importantes entre provincias.
*   Analizar el comportamiento de pequeños vs. medianos productores.
*   Generar información estratégica para el sector agropecuario.

Este enfoque permite transformar datos dispersos del SENASA en información estratégica para la toma de decisiones.

---

## 📊 Conclusiones Principales

### 🗺️ Distribución Geográfica

| Provincia | % como Origen | % como Destino | Observación |
|-----------|--------------|----------------|-------------|
| **Buenos Aires** | 34.2% | 37.7% | Principal hub ganadero del país |
| **Santa Fe** | 8.4% | 15.8% | Segundo destino más relevante |
| **Córdoba** | 9.9% | 8.9% | Importante tanto en origen como destino |
| **Entre Ríos** | 7.4% | 6.5% | Flujo significativo hacia frigoríficos |
| **La Pampa** | 6.9% | 5.2% | Rol clave en producción de novillos |

> 💡 **Hallazgo:** Buenos Aires concentra más de un tercio de los movimientos, lo que la convierte en el nodo central de la logística ganadera argentina.

---

### 🏢 Perfil del Productor

| Categoría | Definición (cabezas/año) | % Novillos | % Novillitos |
|-----------|---------------------------|------------|--------------|
| **Microproductor** | < 50 | 60.5% | 60.5% |
| **Pequeño** | 50 - 200 | 24.6% | 24.5% |
| **Mediano** | 200 - 500 | 9.9% | 10.0% |
| **Grande** | > 500 | 5.0% | 5.0% |

> 💡 **Hallazgo:** El 85% de los productores son micro o pequeños, validando el enfoque del proyecto en este segmento.

---

### 🎯 Destino Final del Ganado

| Tipo de Animal | Frigorífico | Establecimiento | Remate/Feria |
|---------------|-------------|-----------------|--------------|
| **Novillo** | 60.9% | 28.5% | 10.6% |
| **Novillito** | 46.1% | 43.6% | 10.4% |

> 💡 **Hallazgo:** El frigorífico es el destino predominante, especialmente para novillos, lo que refleja el enfoque en producción cárnica.

---

### 🤖 Rendimiento de Modelos Predictivos

| Modelo | Categoría | MAE | R² | Observación |
|--------|-----------|-----|-----|-------------|
| **XGBoost** | Novillo | 3.22 | 0.93 | Bueno en entrenamiento, limitado por dispersión |
| **XGBoost** | Novillito | 3.48 | 0.86 | Mayor volatilidad en los datos |
| **LSTM (Series de Tiempo)** | Novillo | ±70 cabezas | - | Mejor para patrones estacionales |

> ⚠️ **Desafío:** La alta dispersión de los datos (CV > 240%) limita la precisión de los modelos. Se recomienda ponderación por volumen o técnicas de muestreo.

---

### 🗓️ Patrones Estacionales Identificados

#### ✅ Mejores momentos para **COMPRA** (adquirir ganado)

| Mes | Provincias Recomendadas |
|-----|------------------------|
| **Enero - Febrero** | Córdoba · La Pampa · Santa Fe · Entre Ríos |
| **Junio** | Buenos Aires |

#### ✅ Mejores momentos para **VENTA** (comercializar)

| Mes | Provincias Recomendadas |
|-----|------------------------|
| **Febrero - Marzo** | Buenos Aires · Santa Fe · Córdoba · La Pampa |
| **Mayo** | Entre Ríos |

> 📌 **Nota:** Las recomendaciones son orientativas. MAE actual ≈ ±70 cabezas.

---

## 🛠 Stack del Proyecto

*   🐍 **Python** (Lenguaje de programación)
*   📊 **Pandas** (Manipulación de datos)
*   📈 **Matplotlib / Seaborn** (Visualización de datos)
*   📋 **Excel** (Carga de datos)
*   🧠 **Scikit-Learn** (Preprocesamiento y modelado)
*   🕥 **TensorFlow** (Series de tiempo con LSTM)

---

## 👤 Autor

**Camila Ayelén Durand**  
*Data Analytics | Data Science | AgTech Interest*  
📍 Argentina | Disponible para remoto/híbrido  
📧 camiladurand2097@gmail.com  

💬 *¿Encontraste un bug o tenés una sugerencia? [Abrí un issue](https://github.com/Camila20197/Futura-Ganadera-Data-Science-III/issues)*

### 🔗 Conecta conmigo

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/camila-ayelen-durand/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Camila20197)

---

> *Proyecto realizado como parte del Curso Data Science II - Coderhouse*  
> 🐄 *"Transformo datos del campo en decisiones inteligentes"*

---

## 🚀 Próximos Pasos

- [ ] Reducir MAE a < 50 cabezas mediante ensembling de modelos
- [ ] Incorporar variables externas (clima, precios internacionales)
- [ ] Desarrollar dashboard interactivo para productores
- [ ] Validar modelo con datos de años posteriores (2019-2020)

---

⭐ *Si este proyecto te resultó útil, considerá darle una estrella al repositorio.*
