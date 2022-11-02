# Introducción
En este práctico analizaremos las estadísticas del alineamiento que realizamos en la actividad práctica anterior. Luego utilizaremos un programa de visualización de alineamientos, que nos permite navegar a través de la anotación genómica completa. Por último, realizaremos conteo de reads que corresponde a la primera parte de los cálculos de expresión.
El objetivo final de esta actividad es familiarizarse con las estadísticas de alineamiento, el proceso de visualización y conteo de reads.  A la vez, esperamos que al final del práctico puedas realizar este tipo de análisis de manera independiente y conociendo la metodología detrás del análisis.

## Actividad 1. Análisis de estadísticas de alineamiento y control de calidad

En esta actividad revisaremos las estadísticas de alineamiento que se pueden calcular en base a los archivos BAM que fueron creados por `HiSat2`. 

### A) Determinación de porcentaje de mapeo. 

Para esto, debes revisar el reporte de los resultados del alineamiento el cual fue guardado al momento de correr `HiSat2`. Reportes similares pueden ser calculados para los archivos BAM usando una de las opciones del programa SamTools.

**Ejercicio 1**
* Indique el número total de reads mapeados y el % de reads que no mapearon en base sus reportes
* Obtenga un reporte de mapeo utilizando el programa Samtools.
*    Revise el manual de Samtools la flagstats (http://www.htslib.org/doc/samtools.html)
*    ¿Qué tipo de estadísticas entrega esta función?
*    Incluya el reporte entregado por Samtools flagstats.
*    ¿El porcentaje de mapeo era el esperado? Por qué?


### Calculo de parámetros de calidad del alineamiento asociados a la naturaleza de la librería secuenciada.

Para realizar este tipo de cálculos utilizaremos el programa RSeQC. Este programa nos permitirá evaluar los siguientes parámetros:  
 
**a) evaluar 3’-5’ bias** <br />

**b) saturación de uniones de splicing** <br />

**c) PCR bias** <br />

<br />

> Recuerda que para algunos cálculos es necesario ordenar por coordenadas e indexar el archivo BAM.

<br />

Revisa la página y el [manual de RSeQC](http://rseqc.sourceforge.net/#use-pip-to-install-upgrade-rseqc-recommended) para encontrar más información con respecto a sus funciones. 
<br />
En el cluster el programa ha sido previamente instalado. Para Instalar RSeQC, se recomienda utilizar pip:<br />

    ` $ sudo pip install RSeQC `

Chequea la instalación escribiendo en la consola: <br />

    ` $ geneBody_coverage.py –h `

Si la instalación resultó sin problemas, debería imprimirse la descripción de esta función (también te servirá para saber si esta instalado). 

> Entre los inputs necesarios para realizar los cálculos con RSeQC, se requiere la anotación de los “gene models” en formato BED (12 columnas). Este archivo fue creado transformado la anotación gtf de la siguiente forma: 
>
> /usr/local/src/ExpressionAnalysis-ea-utils-10c2192/clipper/gtf2bed /home/Materiales_Magister/Annotation/Danio_rerio.GRCz11.106.gtf > Danio_rerio.GRCz11.106.bed 
<br />
<br />

**Ejercicio 2**
* De los parámetros mencionados anteriormente: <br />
    a) ¿Qué funciones del programa RSeQC debemos utilizar? <br />
    b) Para cuales de estas funciones necesitamos ordenar o indexar los archivos BAM

* Realice el cálculo de 3’-5’ bias, saturación de uniones de splicing y PCR bias. Incluya los gráficos generados para cada cálculo y explíquelos con sus palabras
*    ¿Son esperables sus resultados? (discuta)




