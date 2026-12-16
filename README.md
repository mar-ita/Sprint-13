# Barcelona bajo el sol
### El diseño urbano como termómetro del calor

Análisis de la temperatura superficial, las características urbanas y la población vulnerable en los 73 barrios de Barcelona.

## Resumen

El diseño urbano condiciona el comportamiento térmico de las ciudades, pero no todos los barrios presentan las mismas características ni alcanzan las mismas temperaturas. Este estudio analiza las diferencias de temperatura superficial entre los 73 barrios de Barcelona, su relación con las características urbanísticas, ambientales y geográficas, y su coincidencia con la presencia de población vulnerable al calor.

Para ello, se integran imágenes de satélite Landsat del verano de 2026 con datos de vegetación, edificación, población y geografía. El análisis combina estadística descriptiva, mapas, correlaciones de Spearman y comparaciones entre grupos.

Los resultados muestran una diferencia de 11,2 °C entre el barrio más cálido y el más fresco, e identifican 19 puntos calientes (*hotspots*). La vegetación y la superficie construida presentan las asociaciones más intensas con la temperatura entre las variables cuantitativas analizadas. Al incorporar criterios de vulnerabilidad demográfica, se seleccionan 12 barrios en los que residen 48.853 personas pertenecientes a los grupos de edad considerados vulnerables.

El estudio pone de manifiesto el potencial del análisis de datos como herramienta de apoyo al diseño urbano, tanto para comprender las diferencias térmicas dentro de la ciudad como para orientar la selección de zonas prioritarias de actuación.

## 01. Contexto y motivación

Este proyecto nace de la curiosidad por entender las diferencias térmicas dentro de la ciudad desde una doble perspectiva: la arquitectura y el análisis de datos.

Desde la arquitectura sabemos que el diseño urbano condiciona el clima de nuestras calles, y el análisis de datos nos permite explorar y cuantificar estas relaciones.

Además, el calor no afecta a todos por igual. Los niños de 0 a 4 años y las personas de 75 años o más se encuentran entre los grupos más sensibles a las altas temperaturas. Por ello, no solo interesa conocer dónde hace más calor, sino también quién vive en esos barrios, para identificar dónde sería importante actuar.

## 02. Objetivos

El proyecto busca responder a tres preguntas:

- **Identificar:** ¿Dónde hace más calor en Barcelona?
- **Comprender:** ¿Qué características urbanas, ambientales y geográficas están relacionadas con el calor?
- **Priorizar:** ¿Dónde coincide el calor con una mayor vulnerabilidad de la población?

## 03. Datos y fuentes

El análisis integra información de cinco familias de variables:

| Familia | Variables principales |
|---|---|
| Temperatura | Temperatura superficial |
| Vegetación | NDVI y arbolado viario |
| Edificación | Superficie construida, usos y altura |
| Geografía | Altitud y frente marítimo |
| Población | Población total y población vulnerable (de 0 a 4 años y de 75 años o más) |

**Fuentes de datos:**

- Open Data Barcelona.
- Dirección General del Catastro.
- USGS — Landsat 8 y 9.
- Institut Cartogràfic i Geològic de Catalunya (ICGC).

## 04. Metodología

La unidad de análisis es el barrio, con un total de 73 observaciones.

El proyecto se estructura en seis notebooks de preparación de datos y un notebook final de integración y análisis exploratorio.

El análisis incluye:

- Obtención, limpieza, transformación e integración de datos.
- Procesamiento de información geoespacial.
- Análisis exploratorio y visualización de datos.
- Identificación de hotspots térmicos.
- Análisis de nueve hipótesis mediante correlaciones de Spearman, la prueba U de Mann-Whitney y comparaciones descriptivas.
- Análisis de sensibilidad excluyendo los tres barrios de mayor altitud.
- Identificación de barrios prioritarios mediante criterios térmicos y demográficos.

## 05. Principales resultados

- **11,2 °C** de diferencia entre el barrio con mayor y menor temperatura superficial.
- **19 barrios** identificados como hotspots térmicos.
- La vegetación y la superficie construida presentan las asociaciones más intensas con la temperatura entre las variables cuantitativas analizadas.
- Los barrios con frente al mar abierto presentan una mediana de temperatura **1,66 °C inferior** a la del resto.
- **12 barrios prioritarios**, en los que coinciden temperaturas elevadas y un número o porcentaje elevado de población vulnerable.
- **48.853 personas vulnerables por edad** residen en estos 12 barrios.

## 06. Estructura del proyecto

| Notebook | Contenido |
|---|---|
| 01 · Barrios | Base territorial y límites administrativos |
| 02 · Edificación | Características del tejido construido |
| 03 · Arbolado | Distribución del arbolado municipal |
| 04 · Temperatura y NDVI | Procesamiento de imágenes satelitales |
| 05 · Población | Características demográficas y vulnerabilidad por edad |
| 06 · Geografía | Altitud y clasificación del frente marítimo |
| 07 · Unión y EDA | Integración de datos, análisis y resultados |

## 07. Herramientas y tecnologías

### Obtención y procesamiento de datos geoespaciales

- **Google Earth Engine:** obtención y procesamiento de imágenes satelitales Landsat para el cálculo de la temperatura superficial y el NDVI.
- **QGIS:** tratamiento de información cartográfica, procesamiento de capas vectoriales y ráster, operaciones espaciales y agregación de datos a escala de barrio.

### Análisis y visualización de datos

- **Python y Google Colab:** desarrollo de los notebooks de preparación, integración y análisis de datos.
- **Pandas y NumPy:** limpieza, transformación y tratamiento de datos.
- **GeoPandas:** análisis y representación de información geográfica.
- **Matplotlib:** visualización de datos.
- **SciPy:** análisis estadístico y contraste de hipótesis.

## 08. Limitaciones

El estudio analiza la temperatura superficial, no la temperatura del aire ni el confort térmico de las personas.

Los resultados representan asociaciones estadísticas y no permiten establecer relaciones de causalidad.

La escala de barrio puede ocultar diferencias térmicas dentro de un mismo territorio. Asimismo, la vulnerabilidad se analiza únicamente a partir de criterios de edad, sin incorporar otros factores socioeconómicos o de salud.

## 09. Líneas futuras

Como continuación del proyecto, se plantea desarrollar un modelo de regresión múltiple que permita estudiar conjuntamente las características urbanas y explorar posibles escenarios de mejora térmica.

También sería interesante incorporar información sobre la temperatura del aire, la superficie de sombra y la cobertura de las copas de los árboles.

## Autoría y mentoría

**Autora:** Mar Orts

**Mentor:** Dagoberto Itriago

Proyecto final de Data Analytics — IT Academy, 2026.
