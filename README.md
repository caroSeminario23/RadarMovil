# RadarMovil: Inteligencia de Datos en Seguridad Móvil
![Analítica de datos](https://img.shields.io/badge/Analítica%20de%20datos-50BC38)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-38BCAC)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

![Visualización Resumen](images/Hoja_1_1.png)

## 1. Descripción del proyecto
Este proyecto consiste en el desarrollo de un dashboard interactivo y un modelo predictivo para analizar el comportamiento de los equipos móviles sustraídos, perdidos y recuperados en el Perú. Utilizando datos históricos reportados por las principales operadoras (América Móvil, Telefónica, Entel, Viettel, entre otras), el proyecto busca no solo describir el pasado, sino **anticipar el futuro** mediante modelos de series de tiempo, permitiendo a las autoridades y empresas tomar decisiones preventivas y optimizar sus estrategias de recuperación.

**VERSIÓN 1.0**

### 1.1. Más detalle del dashboard

1. **Resumen Ejecutivo:** KPIs principales (Total de equipos perdidos, sustraídos, recuperados e incidencia por cada 100,000 habitantes) y evolución histórica.
    ![Visualización 1](images/Hoja_1_1.png)
    ![Visualización 1](images/Hoja_1_2.png)

2. **Análisis por empresa:** Índice de recuperación por operadora y gráfico de Pareto mostrando la concentración del mercado.
    ![Visualización 2](images/Hoja_2.png)

3. **Estacionalidad y Calidad:** Comparativa de estados mes a mes por año, matriz de calor y gráfico de detección de anomalías (outliers).
    ![Visualización 3](images/Hoja_3.png)

4. **Predicciones:** Proyección de incidentes a 12 meses vista, utilizando modelos de series de tiempo y mostrando la línea base histórica frente a la predicción.
    ![Visualización 4](images/Hoja_4.png)

5. **Modelo de Datos:** Esquema de estrella (Snowflake) implementado en Power BI para garantizar el rendimiento y la escalabilidad.
    ![Visualización 5](images/Modelo.png)

### 1.2. Contenido del proyecto
- Archivo editable del dashboard (.pbix)
- [Archivo fuente - Data real (.xlsx)](https://www.datosabiertos.gob.pe/dataset/n%C3%BAmero-de-equipos-m%C3%B3viles-reportados-como-sustra%C3%ADdos-perdidos-y-recuperados-osiptel)
- [Archivo predicciones (.csv)](Predicciones_Propher.csv)
- Notebook de entrenamiento (`.ipynb`): Modelo Prophet
- Archivos procesados (separación de tablas de hechos y dimensiones) (.csv):
    - `FACT_EQUIPOS`
    - `FACT_PREDICCIONES`
    - `DIM_EMPRESA`
    - `DIM_ESTADO`
    - `DIM_CALENDARIO`
    - `DIM_POBLACION`

## 2. Metodología y Modelo Predictivo
Para la analítica predictiva, se utilizó **Python** con la librería **Prophet**. 
- Los datos se agruparon por `ID_Empresa` e `ID_Estado`, generando un modelo independiente para cada combinación con suficiente historial.
- Se aplicaron validaciones para evitar modelos con series planas o datos insuficientes.
- Se generaron predicciones a 12 meses con intervalos de confianza al 95%.
- Los resultados se exportaron en un archivo `.csv` y se integraron al modelo de datos relacional `FACT_PREDICCIONES`.

## 3. Estado del proyecto
![Badge Finalizado](https://img.shields.io/badge/STATUS-FINALIZADO-green)

## 4. Tecnologías utilizadas
![Windows 11](https://img.shields.io/badge/Windows%2011-%230079d5.svg?style=for-the-badge&logo=Windows%2011&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Power Bi](https://img.shields.io/badge/power_bi-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Jupyter Notebook](https://img.shields.io/badge/jupyter-%23FA0F00.svg?style=for-the-badge&logo=jupyter&logoColor=white)

## 5. Guía de instalación
1. Clonar el repositorio en su carpeta de preferencia:
    ```
    https://github.com/caroSeminario23/RadarMovil
    ```
2. Asegurarse de tener instalado **Python 3.11** (recomendado para compatibilidad con Prophet).
3. Instalar las dependencias necesarias:
    ```
    pip install -r requirements.txt
    ```