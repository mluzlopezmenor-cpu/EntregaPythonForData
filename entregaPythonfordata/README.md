##### **APLICACIÓN DE CONOCIMIENTOS DEL MÓDULO PYTHON FOR DATA 📊**





###### DESCRIPCIÓN GENERAL DEL PROYECTO



El objetivo de este proyecto es poner en práctica las herramientas estudiadas en las unidades "Python" y "Python for data" mediante el análisis de los datos obtenidos en campañas de marketing telefónico de una institución bancaria portuguesa.





###### LIBRERÍAS UTILIZADAS



El análisis se ha realizado utilizando las siguientes librerías de Python:



* pandas – carga, limpieza y manipulación de datos



* numpy – operaciones numéricas



* matplotlib – visualización básica



* matplotlib.dates – gestión avanzada de ejes temporales (formato y frecuencia de fechas)



* seaborn – visualización estadística



* openpyxl – dependencia necesaria para que pandas pueda leer archivos Excel (.xlsx)





###### ESTRUCTURA DEL REPOSITORIO



📦 entrega\_Python\_for\_data/

│

├── 📁 datos/

│   ├── 📁 originales/  						# Datos originales proporcionados (CSV y Excel)

&#x20;   └── bank-additional.csv     		# Fichero CSV

&#x20;   └── customer-details.xlsx			# Fichero Excel

│   └── 📁 procesados/        					# Datos limpios y transformados generados durante el análisis

&#x20;  │└── customer-bank-procesado.csv		# Fichero CSV después de limpieza y transformación

&#x20;   └── customer-details-procesado.xlsx		# Fichero Excel después de limpieza y transformación

&#x20;   └── fichero\_union.csv			# Unión del fichero Excel y del fichero CSV

&#x20;   └── df\_entrega.csv				# Fichero CSV para el análisis



├── 📁 notebooks/

│   └── preparacion.ipynb       # Notebook con la limpieza y la preparación de los datos

&#x20;   └── analisis.ipynb		# Notebook con las visualizaciones y el análisis

│

├── README.md                	# Informe completo del proyecto y documentación





###### DESCRIPCIÓN DE LOS DATOS UTILIZADOS



Los datos con los que se ha trabajado están en dos ficheros:



* **bank-additional.csv,** que contiene información detallada sobre el cliente y sobre las llamadas efectuadas durante la campaña.



* **customer-details.xlsx**, que contiene información sobre las características demográficas y comportamiento de compra de los clientes del banco. Consta de tres hojas, con los clientes incorporados al banco en 2012, 2013 y 2014.





###### LIMPIEZA Y TRANSFORMACIÓN



Como paso previo al análisis de los datos, se ha realizado un proceso de limpieza y transformación de los datos de los dos ficheros con el objetivo de trabajar con un dataset final limpio y coherente que permita extraer conclusiones relevantes.



1. Pasos previos
1.1. Carga de ficheros
1.2. Adición de la columna "Año"
1.3. Unión de las 3 hojas del Excel
1.4. Obtención de información general
2. Limpieza del fichero Excel

&#x20;  2.1. Eliminación de la columna "Unnamed: 0"

&#x20;  2.2. Comprobación de datos (tipos de datos, existencia de duplicados en la columna ID, existencia de nulos)

&#x20;  2.3.	Comprobación de la coherencia de los datos (existencia de negativos, de números excesivamente altos, distribución de ingresos, 	distribución del número de llamadas)

&#x20;  2.4. Guardado del fichero resultante

&#x20;  2.5. Conclusión



3\. Limpieza y transformación del fichero CSV

&#x20;  3.1. Comprobación de datos (contenido columna "contact", rango de valores de las columnas "latitude" y "longitude")

&#x20;  3.2. Eliminación de las columnas "Unnamed: 0", "latitude" y "longitude"

&#x20;  3.3. Conversión de tipos (float64 a Int64, str a float64, str a date y str a Int64)

&#x20;  3.4. Tratamiento de valores nulos (columnas categóricas "Desconocido", columna "date" por la mediana, columnas numéricas por la mediana, columnas sí/no por cero)

&#x20;  3.5. Comprobación de la coherencia de los datos (valores de columnas categóricas y rangos numéricos)

&#x20;  3.6. Visualización de distribuciones y outliers (histogramas y boxplots)

&#x20;  3.7. Guardado del dataframe df\_bank\_procesado como CSV

&#x20;  3.8. Conclusión



4\. Unión de los ficheros Excel y CSV

&#x20;  4.1. Comprobación de columnas clave

&#x20;  4.2. Unión de ficheros mediante left join

&#x20;  4.3.	Guardado del dataframe resultante como CSV

&#x20;  4.4. Validaciones posteriores a la unión (longitud, existencia de duplicados, existencia de nulos, existencia de duplicados en ID, rangos, valores únicos en columnas categóricas,    	columnas finales)

&#x20;  4.5. Conclusión



5\. Limpieza del fichero de unión

&#x20;  5.1. Eliminación de la columna "id\_"

&#x20;  5.2.	Detección de filas del Excel sin correspondencia en el CSV

&#x20;  5.3. Clasificación de clientes según participación en la campaña

&#x20;  5.4. Guardado del dataframe df\_union\_procesado como CSV

&#x20;  5.5. Conclusión



6\. Conclusiones finales





###### ANÁLISIS EXPLORATORIO DE LOS DATOS



En este apartado se busca descubrir patrones, detectar anomalías y obtener una comprensión general del conjunto de datos para orientar adecuadamente el análisis final.





1\. Pasos previos

&#x20;  1.1. Carga del fichero procesado

&#x20;  1.2. Comprobación de datos (tamaño, columnas, información general, tipos de datos, medidas básicas)

&#x20;  1.3. Recuperación del tipo de datos del dataframe final después de la limpieza

&#x20;  1.4. Revisión y estandarización de categorías en variables categóricas



2\. Visualizaciones

&#x20;  2.1. Visualización de variables numéricas (histogramas, boxplots e interpretación)

&#x20;  2.2. Visualización de variables categóricas (barplots e interpretación)

&#x20;  2.3. Visualización de variables de fecha (lineplots, creación de columnas e interpretación)

&#x20;  2.4. Tratamiento de outliers

&#x20;  2.5. Correlaciones (visualización e interpretación)

&#x20;  2.6. Conclusión



3\. Síntesis del análisis exploratorio (resultados, interpretación y hallazgos)

&#x20;  3.1. Definición de la variable clave

&#x20;  3.2. Análisis descriptivo del dataset

&#x20;  3.3. Análisis de correlaciones (relación entre variables numéricas y la variable objetivo)

&#x20;  3.4. Conclusión

&#x20;

4\. Conclusiones finales

&#x20;

###### 

###### CONCLUSIONES TÉCNICAS FINALES DEL PROYECTO



El proyecto ha permitido construir un dataset depurado, coherente y adecuado para su análisis mediante la integración de distintos ficheros, la corrección de tipos de datos y la estandarización de categorías heterogéneas. Estas transformaciones han dado consistencia al conjunto de datos y han facilitado su interpretación posterior.



El análisis exploratorio ha descrito con detalle las características del dataset, identificando distribuciones numéricas asimétricas, valores extremos coherentes con el contexto y concentraciones claras en determinadas categorías. También ha permitido observar variaciones temporales en la captación de nuevos clientes y en el volumen de contactos, así como confirmar que las relaciones lineales entre la mayoría de variables numéricas son débiles. La variable objetivo "y" no presenta dependencias claras de otras variables, lo que indica que la contratación del producto no puede explicarse mediante la información disponible.



En conjunto, el proyecto ha dado lugar a un dataset limpio y ha proporcionado una comprensión sólida de sus características y limitaciones. Este trabajo establece una base fiable para futuros análisis más profundos orientados a estudiar los factores que influyen en la contratación del producto.





###### CONCLUSIONES PERSONALES SOBRE EL PROYECTO Y PUNTOS A MEJORAR



En lo personal, este proyecto ha ayudado a tener una estructura clara para EDAs futuros y a ser consciente de la utilidad de las funciones, ya que inicialmente, parecía forzado introducirlas por tratarse de un dataset relativamente pequeño.



También ha permitido mejorar la forma de documentar los pasos dados, entender mejor cómo relacionar el README con los notebooks y ver la necesidad de justificar las decisiones tomadas.



Para futuros proyectos sería conveniente planificar con mayor anticipación las etapas de limpieza y transformación, evitando así realizar ajustes adicionales durante la fase de anàlisis y profundizar en las explicaciones de los criterios adoptados en cada acción de modo que todas queden completamente justificadas y documentadas.



En relación a la campaña de marketing, se propone incluir





###### PRÓXIMOS PASOS



En relación a la campaña de marketing, sería conveniente incorporar preguntas como “¿Qué le ha motivado a contratar o no el producto?” o “¿Qué otros productos contrataría?”, ya que permitirían complementar el análisis con información directa de los clientes, muy útil para futuras estrategias comerciales.



En cuanto al desarrollo personal, el paso más inmediato es realizar el proyecto final del curso para avanzar en el dominio de los conocimientos practicados en las entregas anteriores.

