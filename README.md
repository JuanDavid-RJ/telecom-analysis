# telecom-analysis
# Análisis de Clientes – ConnectaTel

## Objetivo del proyecto

Analizar el comportamiento de los clientes de ConnectaTel, una empresa de telecomunicaciones en Latinoamérica, mediante la exploración y limpieza de datos, con el propósito de identificar patrones de consumo, detectar comportamientos atípicos y segmentar clientes según su edad y nivel de uso.

Los resultados buscan generar insights que permitan mejorar los planes comerciales y desarrollar estrategias de retención y fidelización.

## Datasets utilizados

El proyecto utiliza tres archivos CSV:

| Dataset | Descripción |
|---|---|
| `plans.csv` | Información de los planes: precios, minutos, mensajes, GB y costos adicionales. |
| `users_latam.csv` | Información de los clientes: edad, ciudad, fecha de registro, plan y cancelaciones. |
| `usage.csv` | Registro del uso de los servicios: llamadas, mensajes, fechas y duración. |

## Etapas del análisis

El proyecto se desarrolla en las siguientes etapas:

1. **Exploración de datos:** revisión de la estructura, dimensiones, columnas y tipos de datos.
2. **Calidad de datos:** identificación de valores nulos, duplicados, sentinels e inconsistencias.
3. **Limpieza de datos:** tratamiento de valores inválidos, estandarización de fechas y revisión de datos faltantes.
4. **Análisis de uso:** agrupación de llamadas y mensajes por cliente y cálculo de minutos consumidos.
5. **Análisis estadístico:** visualización de distribuciones mediante histogramas y boxplots, e identificación de outliers usando el método IQR.
6. **Segmentación de clientes:** clasificación según nivel de uso (Bajo uso, Uso medio y Alto uso) y edad (Joven, Adulto y Adulto Mayor).
7. **Insights ejecutivos:** interpretación de resultados y elaboración de recomendaciones comerciales para ConnectaTel.

## 🛠️ Herramientas utilizadas

- Python
- Pandas: manipulación y limpieza de datos.
- NumPy: operaciones y segmentación.
- Matplotlib: visualización de datos.
- Seaborn: gráficos estadísticos.

## Cómo ejecutar el proyecto

El análisis se encuentra desarrollado en un notebook de Jupyter (`.ipynb`).

Se puede ejecutar utilizando **Google Colab**:

1. Descargar o clonar este repositorio.
2. Abrir [Google Colab](https://colab.research.google.com/).
3. Seleccionar **Archivo → Subir notebook**.
4. Cargar el notebook `S7 Version-Estudiante-Project-ConnectaTel.ipynb`.
5. Cargar los tres datasets (`plans.csv`, `users_latam.csv` y `usage.csv`).
6. Verificar las rutas de acceso a los archivos CSV en las celdas de carga de datos.
7. Ejecutar las celdas en orden, desde el inicio hasta el final del notebook.

### Instalación de librerías

Si es necesario, instalar las dependencias con:

```python
!pip install pandas numpy matplotlib seaborn
```

## Guía de reproducción

Para reproducir el análisis:

- Mantener los tres datasets originales disponibles.
- Ejecutar las celdas del notebook en orden.
- Verificar que los procesos de limpieza y transformación se ejecuten correctamente.
- Generar nuevamente las visualizaciones y las segmentaciones.
- Consultar la sección final para revisar los insights y recomendaciones del negocio.

## Resultado esperado

Obtener una visión general del comportamiento de los clientes de ConnectaTel, identificar patrones de consumo y detectar oportunidades comerciales mediante la segmentación de usuarios y el análisis de sus hábitos de uso.

Obtener una visión general del comportamiento de los clientes de ConnectaTel, identificar patrones de consumo y detectar oportunidades comerciales mediante la segmentación de usuarios y el análisis de sus hábitos de uso.
