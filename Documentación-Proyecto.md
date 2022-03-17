# Título 
Panorama de la educación mundial de 2010 a 2019

# Problemática o historia

El concepto de capital humano empieza a ser tomado en cuenta en 1934 gracias a Schumpeter (1934) quien expone la inteligencia humana como un factor de producción significativo e intencional, que llevada a la interacción en una sociedad genera un conjunto de ideas que permite el desarrollo de habilidades empresariales, promover las innovaciones, y ser elemento revolucionario de cambio. Tal y como afirma Case (1989), el desarrollo intelectual alcanzado en la edad madura es producto directo de las potencialidades desarrolladas desde el nacimiento y en la educación del infante. También se ha demostrado la relación entre crecimiento económico e inversión en la educación, así como la relación entre la asistencia escolar y el desarrollo cognitivo que esto genera, invirtiendo desde temprana edad en la habilidades y destrezas de lo que será a futuro la mano de obra. Sin embargo, no todos los países tienen un ritmo de desarrollo en educación alto, algunos, de hecho, no pueden garantizar a todos sus ciudadanos un nivel mínimo de estudio hasta secundaria. 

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

  * Education index
  * Expected years of schooling
  * Government expenditure on education
  * Mean years of schooling
  * Population with at least some secondary education (% ages 25 and older)
  * Population with at least some secondary education, female (% ages 25 and older)
  * Population with at least some secondary education, male (% ages 25 and older)

## Justificación de la selección de variables 

La selección de variables se dio de lo general a lo particular. Lo anterior se traduce en que se parte de la población mundial total que se encuentra organizada territorialmente a través de países, quienes son medidos por las Naciones Unidas con un índice de desarrollo humano. Este índice, a su vez, está compuesto por medidas contenidas dentro de macrovariables como salud o educación.  

Nuestro enfoque abarca el uso de los datos contenidos en la macrovariable educación. Entonces, se pretende desplegar el índice de educación de los países, índice que se alimenta del gasto público de los gobiernos en educación. Con este gasto, las instituciones implementan políticas públicas para mejorar la calidad de vida de las personas, en especial las más afectadas por la desigualdad, creando así sistemas de protección social. 

Sin embargo, estas políticas deben evaluarse por medio de medidas/métricas que permitan comparar la expectativa contra la realidad. Así llegamos a una comparativa entre la media los años que se espera la población estudie contra los años realmente estudiados. La finalidad de esta comparación es aproximarse a encontrar puntos de similitud o disimiles en la aplicación de las políticas a la sociedad. 

Ahora bien, el verdadero punto de inflexión, tal y como se expone en la problemática, tiene que ver con el nivel mínimo de educación que se espera alcancen los países (educación básica y secundaria), puesto que en este punto es donde se forjan las bases para detener el avance de las desigualdades a nivel educativo, brindando las mismas oportunidades todas las personas. Por esta razón, se contrastan, con base en el género, las proporciones de individuos mayores de 25 años que han recibido al menos hasta educación secundaria. Dicho contraste permite que como ciudadanos nos cuestionemos sobre la aplicación del gasto y el funcionamiento de las políticas de desarrollo educativo, si existen o no fallas y cómo podemos trazar rutas para vigilar el trabajo de los gobernantes. 

## Extracción de datos
Todos estos datos fueron extraídos directamente del sitio web en formato CSV mediante un proceso manual, sólo es necesario seleccionar el reporte de interés y sitio de manera automática presenta la opción de descarga como se muestra en la siguiente imagen. 

![Descarga de CSV](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/datos_en_crudo.png)

Los fueron recuperados el día _**4 de Marzo de 2022**_ y se encuentran disponibles de igual forma en este repositorio. Puedes acceder a el en el siguiente enlace: [Datos originales](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/Datos_originales) 

## Limpieza y Modelado de datos
El proceso de limpieza y modelado de datos se realizo mediante la ejecución de un script desarrollado en Python, el cual ejecuta las instrucciones necesarias para arrojar como salida un CSV que unifica los todos los indicadores por país para poder ser usados en nuestro sitio Web. Para poder ejecutar el script es necesario cumplir con los siguientes puntos. 

### Pre-requisitos
* Descarga de archivos CSV del sitio web, estos deben estar alojados en la misma ruta donde se tenga alojado el script
* Instalación de Python 3.8.8 o superior : [Python 3.8.8](https://www.python.org/downloads/release/python-388/) 
* Instalación de la librería pandas: [Pandas](https://pandas.pydata.org/docs/getting_started/install.html)

Opcional

* Instalación de Git para la clonación del proyecto. Esto es opcional debido a que con la descarga del archivo .py es suficiente
### Ejecución del script 
Para correr el archivo ejecuta la instrucción 
```python
py format_data.py
```
O de igual forma puedes utilizar la consola de tu IDE para la ejecución. Al finalizar la ejecución se genera el archivo proyecto_data.csv listo para ser cargado en Google Data Studio

### Código
Puedes encontrarlo en el siguiente enlace:
* [format_data.py](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Code/format_data.py)
El código esta debidamente comentado para un mejor entendimiento y de igual forma, los apartados de Limpieza de datos y Modelamiento buscan describir y documentar la lógica detrás del código. 

### Estructura original de los datos
Cada uno de los indicadores se encuentran separados, es decir, cada CSV corresponde a un indicador diferente con una estructura similar a la que se observa en la siguiente imagen: 
![Estructura original](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/estructura_original.png)
Las características relevantes se los CSV son: 
* Todos los archivos contienen cabeceras y pie de página con anotaciones acorde el indicador seleccionado
* Columna con el HDI Rank de cada país
* Nombre del país
* Rango de años de los que tenemos información disponible 
* Columna vacías entre el rango de los años 
* Filas con información faltante o campos con caracteres como puntos

### Limpieza de datos
#### Limpieza de cabeceras y pie de pagina
Para iniciar el proceso de limpieza de datos se carga cada CSV mediante la implementación del comando read_csv de la librería pandas en Python. Debido a que la información de la cabeceras y pie de página no es información relevante para el objetivo de este proyecto se elimina toda esta información adicionando los parametros skiprows y nrows al momento de de la lectura
```python
df = pd.read_csv('Total population (millions).csv', skiprows = start_valid_rows, nrows = total_rows, encoding='ISO-8859-1')
```
#### Eliminación de columnas vacías entre el rango de los años 
Una vez que el dataframe es generado se procede a la eliminación de columnas vacias entre el rango de años para cada indicador, lo cual se logra mediante la siguiente sentencia
```python
df.drop([col for col in df.columns if 'Unnamed' in col], inplace=True, axis=1)
```
#### Normalización de valores vacíos, nulos y NA 
Para todos aquellos valores que el dataframe registró con estos valores se realiza un reemplazo para normalizar a espacios en blanco.
```python
df.fillna(default_value)
```
#### Selección de los años
Debido a que algunos indicadores presentan rangos diferentes en los años, se tomo la decisión de utilizar únicamente la información que comprende del año 2010 al 2019 

### Modelamiento de datos 
El primer paso fue definir una estructura que nos permitiera consolidar todos los indicadores en un solo CSV que nos facilitara su utilización en Google Data Studio, por lo cual se opto por un formato que tuviera como llaves el país y año seguido de las columnas de todos los indicadores como se ejemplifica a continuación: 

|country|year |hdi_rank|... |
|:-------------------:|---|---|---|
| Afghanistan| 2010| 169|...|
| ...| ...| ...|...|
| Zimbabwe| 2019| 150|...|

Para lograr esto, el script declara un dataframe por cada CSV que se lee donde se almacena el país, año y variable de interés, mientras itera por todas las filas

```python
for idx in df.index:
    country = df['Country'][idx]
    for year,hdi in (df.iloc[idx, idx_start_2010:idx_end]).items() :
        new_row = {
            'country': country,
            'year' : year,
            'hdi': (default_value if hdi == '..' else hdi) }
        formated_df_hdi = formated_df_hdi.append(new_row, ignore_index=True)
```
Al finalizar la lectura de todos los CSV, se realiza un merge de todos los df individuales utilizando como llave al país y año para finalmente generar un solo CSV con toda la información necesaria. 

```python
df_merge = pd.merge(formated_df_tp, formated_df_ei, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_gdp, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_eyos, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_myos, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_psdr, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_pcl, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_hdi, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_hdi, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_pals, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_palsf, how='inner', on=['country','year'])
df_merge = pd.merge(df_merge, formated_df_palsm, how='inner', on=['country','year'])
df_merge.to_csv(r'proyecto_data.csv', index = False)
```
Finalmente tenemos una nueva estructura que se ajusta a nuestras necesidades como se observa en la siguiente imagen: 
![Nueva estructura](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/nueva_estructura.png)

En el siguiente enlace puedes encontrar el CSV: [Datos modelados](https://github.com/WendyBarreda/MIAD_4201_Project/blob/main/Documentation/Datos_modelados/proyecto_data.csv) 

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

# Referencias 

* Case, R. (1989). El desarrollo intelectual: del nacimiento a la edad madura. Paidós Barcelona. 

* Engle, P. L., Fernald, L. C., Alderman, H., Behrman, J., O’Gara, C., Yousafzai, A., de Mello, M. C., Hidrobo, M., Ulkuer, N., Ertem, I., et al. (2011). Strategies for reducing inequalities and improving developmental outcomes for young children in low-income and middle-income countries. The Lancet, 378(9799):1339–1353. 