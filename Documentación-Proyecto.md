# Título 
Panorama de la educación mundial de 2010 a 2019 y la necesidad de estrategias para la población infantil 

# Problemática o historia

# Fuente de datos 
* Programa de Naciones Unidas para el Desarrollo, Reportes de Desarrollo Humano. Más información en: https://hdr.undp.org/en 

# Extracción, limpieza , modelado e implementación de datos

El proceso general se puede resumir como se muestra en el siguiente diagrama, el cual será explicado mas adelante: 

![Diagrama General](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/diagrama_general_procesamiento.png)

## Variables seleccionadas 
El sitio del Programa de Naciones Unidas para el Desarrollo proporciona descargas de más de 150 indicadores globales e índices compuestos para más de 190 países en CSV y PDF. Los conjuntos de datos incluyen definiciones de indicadores y fuentes para los componentes de datos originales. 
Debido a la diversidad de datos hemos decidido limitar el alcance del proyecto al uso de los siguientes indicadores: 

* Grupo: Demography 
  * Total population (millions)
  * Human Development Index (HDI)

* Grupo: Education

  * Child labour
  * Education index
  * Expected years of schooling
  * Government expenditure on education
  * Mean years of schooling
  * Population with at least some secondary education (% ages 25 and older)
  * Population with at least some secondary education, female (% ages 25 and older)
  * Population with at least some secondary education, male (% ages 25 and older)
  * Primary school dropout rate (% of primary school cohort)

## Justificación de la selección de variables 

## Extracción de datos
Todos estos datos fueron extraídos directamente del sitio web en formato CSV mediante un proceso manual, sólo es necesario seleccionar el reporte de interés y sitio de manera automática presenta la opción de descarga como se muestra en la siguiente imagen. 

![Descarga de CSV](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/datos_en_crudo.png)

Los fueron recuperados el día _**4 de Marzo de 2022**_ y se encuentran disponibles de igual forma en este repositorio. Puedes acceder a el en el siguiente enlace: [Datos originales](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/Datos_originales) 

## Limpieza y Modelado de datos
El proceso de limpieza y modelado de datos se realizo mediante la ejecución de un script desarrollado en Python, el cual ejecuta las instrucciones necesarias para arrojar como salida un sólo CSV que unifica los todos los indicadores por país para poder ser usados en nuestro sitio Web

### Estructura original de los datos
Cada uno de los indicadores se encuentran separados, es decir, cada CSV corresponde a un indicador diferente con una estructura similar a la que se observa en la siguiente imagen: 
![Estructura original](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/estructura_original.png)
Las características relevantes se los CSV son: 
* Todos los archivos contienen cabeceras y pie de página con anotaciones acorde el indicador seleccionado
* Columna con el HDI Rank de cada país
* Nombre del país
* Rango de años de los que tenemos información disponible 
* Columna vacías entre el rango de los años 
* Países con información faltante o campos con caracteres como puntos

### Limpieza de datos

#### Limpieza de cabeceras y pie de pagina
Debido a que no es información relevante para el objetivo de este proyecto se elimina toda esta información de 


### Modelamiento de datos 



## Transformación en Google Data Studio 

Se realiza una traducción del nombre de las variables y se cambian los tipos a las variables, para obtener finalmente: 

|Variable|Nombre Final |Tipo de Variable |
|:-------------------:|---|---|
| Year| Año| Fecha|
| Total population (millions) | Población total (en millones) | Numérica|
| Country | País| Geográfica|
| Human Development Index (HDI)| Índice de Desarrollo Humano | Numérica |
| Education index | Índice de Educación | Numérica |
| Government expenditure on education (% of GDP) | Gasto del Gobierno en educación | Numérica |
| Expected years of schooling (years) | Años de educación esperada | Numérica|
| Mean years of schooling | Años de educación promedio | Numérica |

## Referencias 

* Case, R. (1989). El desarrollo intelectual: del nacimiento a la edad madura. Paidós Barcelona. 

* Engle, P. L., Fernald, L. C., Alderman, H., Behrman, J., O’Gara, C., Yousafzai, A., de Mello, M. C., Hidrobo, M., Ulkuer, N., Ertem, I., et al. (2011). Strategies for reducing inequalities and improving developmental outcomes for young children in low-income and middle-income countries. The Lancet, 378(9799):1339–1353. 