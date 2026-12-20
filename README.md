# 📉 Análisis de Datos: Transición Solar en Cuba (2020-2026)

**Autora:** Jenedy
**Materia:** Ciencia de Datos (Primer Proyecto)

## Resumen del Proyecto

Este repositorio contiene el pipeline de datos (ETL), los análisis estadísticos, los cuadernos de Jupyter y el dashboard interactivo desarrollados para investigar la crisis energética en Cuba y la respuesta ciudadana mediante paneles solares. El estudio triangula datos oficiales de la ONEI, datos climáticos de la NASA, registros OSINT y 32 entrevistas primarias validadas.

## Resultados Principales

- **Paradoja de la Eficiencia:** La potencia FV instalada creció un 18.7% (2020-2022), pero la generación real cayó un 7.4%.
- **Brecha de Transparencia:** El 90% de los centros estatales negaron datos, en contraste con la apertura del sector privado y residencial.
- **Motivación Ciudadana:** El 100% de los 32 residentes encuestados afirmó que su motivación no fue el ahorro, sino la **supervivencia** ante los apagones.

👉 **[Informe Técnico Final en PDF](<Docs/Informe_Técnico_Final_Cuba_Solar.pdf>)**

## 📊 Visualizaciones

Las gráficas del proyecto están en la carpeta [`Docs/Img/`](Docs/Img/).

## ⚙️ Estructura del Repositorio

- `data/`: Datos crudos (`data/raw/`) y resultados limpios (`data/clean/`).
- `solineras/`: Código fuente en Python (scripts ETL y dashboard).
- `notebooks/`: Cuadernos de Jupyter con el análisis exploratorio.
- `evidencias/`: Fotos de etiquetas de equipos (validación de datos).
- `Docs/`: Informe final en PDF, documentación y gráficas.
- `Journal/`: Bitácora del proyecto.

## 🚀 Cómo ejecutar el pipeline

1. Instalar dependencias: `pip install -r requirements.txt`
2. Ejecutar el pipeline ETL y de análisis: `python solineras/run_all.py`
3. Abrir el dashboard interactivo: `streamlit run solineras/dashboard.py`

## ⚠️ Límites

- La muestra primaria (N=32) es no probabilística, por lo que los resultados de entrevistas son indicativos y no generalizables a toda la población cubana.
- Hubo un sesgo de no respuesta institucional: el 90% de los centros estatales contactados negó datos.
- Las cifras oficiales pueden estar desactualizadas o ser revisadas por la fuente; contrastar siempre con la publicación más reciente de la ONEI.
