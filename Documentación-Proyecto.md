# Título 
Panorama de la educación mundial de 2010 a 2019 y la necesidad de estrategias para la población infantil 

# Problemática o historia

# Fuente de datos 
* Programa de Naciones Unidas para el Desarrollo, Reportes de Desarrollo Humano. Más información en: https://hdr.undp.org/en 

# Extracción, limpieza , modelado e implementación de datos

El proceso general se puede resumir como se muestra en el siguiente diagrama, el cual será explicado mas adelante: 

![Diagrama General](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/diagrama_general_procesamiento.png)

## Extracción de datos
El sitio del Programa de Naciones Unidas para el Desarrollo proporciona descargas de más de 150 indicadores globales e índices compuestos para más de 190 países en CSV y PDF. Los conjuntos de datos incluyen definiciones de indicadores y fuentes para los componentes de datos originales. 
Debido a la diversidad de datos hemos decidido limitar el alcance del proyecto al uso de los siguientes set de datos: 

* Child labour.csv
* Education index.csv
* Expected years of schooling.csv
* Government expenditure on education.csv
* Human Development Index (HDI).csv
* Mean years of schooling.csv
* Population with at least some secondary education (% ages 25 and older).csv 
* Population with at least some secondary education, female (% ages 25 and older).csv
* Population with at least some secondary education, male (% ages 25 and older).csv

Todos estos datos fueron extraídos directamente del sitio web en formato CSV mediante un proceso manual. 

![Descarga de CSV](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/datos_en_crudo.PNG)

### Variables seleccionadas 

### Justificación de la selección de variables 

### Limpieza de datos


## Transformación en Google Data Studio 

Se realiza una traducción del nombre de las variables y se cambian los tipos a las variables, para obtener finalmente: 