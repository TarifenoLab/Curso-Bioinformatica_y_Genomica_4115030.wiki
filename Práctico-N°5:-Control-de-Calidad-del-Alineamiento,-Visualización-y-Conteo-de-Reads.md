# Introducción
En este práctico analizaremos las estadísticas del alineamiento que realizamos en la actividad práctica anterior. Luego utilizaremos un programa de visualización de alineamientos, que nos permite navegar a través de la anotación genómica completa. Por último, realizaremos conteo de reads que corresponde a la primera parte de los cálculos de expresión.
El objetivo final de esta actividad es familiarizarse con las estadísticas de alineamiento, el proceso de visualización y conteo de reads.  A la vez, esperamos que al final del práctico puedas realizar este tipo de análisis de manera independiente y conociendo la metodología detrás del análisis.

## Actividad 1. Análisis de estadísticas de alineamiento y control de calidad

En esta actividad revisaremos las estadísticas de alineamiento que se pueden calcular en base a los archivos BAM que fueron creados por `HiSat2`. 

### A) Determinación de porcentaje de mapeo. 

Para esto, debes revisar el reporte de los resultados del alineamiento el cual fue guardado al momento de correr `HiSat2`. Reportes similares pueden ser calculados para los archivos BAM usando una de las opciones del programa SamTools.
<br />
Carga el ambiente de conda utilizando el siguiente comando: <br />
`conda activate samtools`

**Ejercicio 1**
* Indique el número total de reads mapeados y el % de reads que no mapearon en base sus reportes
* Obtenga un reporte de mapeo utilizando el programa Samtools.
*    Revise el manual de Samtools la flagstats (http://www.htslib.org/doc/samtools.html)
*    ¿Qué tipo de estadísticas entrega esta función?
*    Incluya el reporte entregado por Samtools flagstats.
*    ¿El porcentaje de mapeo era el esperado? Por qué?


### B) Calculo de parámetros de calidad del alineamiento asociados a la naturaleza de la librería secuenciada.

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

Si la instalación resultó sin problemas, debería imprimirse la descripción de esta función (también te servirá para saber si esta instalado). OJO: este programa esta instalado en (base), osea no esta dentro de ningun ambiente de conda.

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
<br />
<br />
<br />

## Actividad 2. Visualización de los alineamientos <br />
<br />
En esta actividad visualizaremos el alineamiento realizado por HiSat2 usando el programa Integrative Genomics Viewer (IGV). Este programa nos permite realizar una exploración interactiva de datos genómicos y transcriptómicos. 

Revisa el manual de IGV que se encuentra en este [link](https://software.broadinstitute.org/software/igv/UserGuide)
<br />

IGV se encuentra instalado en nuestro cluster bajo un ambiente de conda. <br />
Carga el ambiente de conda utilizando el siguiente comando: <br />
`conda activate samtools`
<br />


Este es un programa con interfase grafica, Para utilizar este programa de visualización de manera remota debemos conectarnos al cluster utilizando X window system. 
* Para esto debes conectarte al cluster nuevamente usando el sgte comando:
    `ssh -X user@IP_cluster`
* Para iniciar el programa debes llamarlo utilizando el comando `igv`
* Si todo funcionó bien debería abrirse una ventana en tu computador local mostrando una interfaz gráfica para IGV
* Para realizar la visualización del alineamiento, el primer paso es crear el genoma del organismo que estamos estudiando. 
*    En el siguientelink se encuentra la información para realizar este paso:  [loadGenome](http://software.broadinstitute.org/software/igv/LoadGenome)

* Una vez cargado el genoma debes cargar tus archivos de alineamiento para poder visualizarlos, recuerda que estos archivos debe estas indexados. Revisa en este link para más información: [IGVfileFormats](http://software.broadinstitute.org/software/igv/AlignmentData#fileformats)


**Ejercicio 3**
Visualiza con IGV un alineamiento de cada tipo celular (Alpha y Beta). 
* Navega manualmente a través de los cromosoma y enfócate en un gen o región genómica que presente una buena cobertura. 
* Colapsa el track del alineamiento y toma un snapshot. 
* Indica el nombre del gen o los genes en los que te enfocaste
* Incluye el snapshop indicando de manera esquemática cada uno de los tracks que se observan.

## Actividad 3. Estimación de la expresión de genes

En esta parte utilizaremos el programa HT-seq y en particular una de sus herramientas que se denomina htseq-count. Esta es una herramienta que nos permite “sobrelapar o cruzar” los archivos. bam (resultados de los alineamientos) con la anotación del genoma y de esta manera obtener el número de reads “sobrelapando” por gen de interés. Este número de reads corresponde a la expresión génica entregada a nivel de gen. Es importante poner atención en reads que solapen más de un gene o aquellos que se encuentren en intrones. La mayoría de las veces queremos excluir este tipo de reads de nuestro analisis!.  Para esto el programa usa diferentes “modos” para estimar la expresión.
  
* Revisa el manual de htseq-count y decide que parámetros utilizar para la estimación de la expresión génica: [ManualHTSeq](https://htseq.readthedocs.io/en/release_0.11.1/count.html)

* Averigua sobre el resultado de los modos (Union, Intersection strict, o Intersection nonempty) para la estimación 

* HTSeq se encuentra instalado en el ambiente de conda 
    `conda activate htseq-count`

Un ejemplo de comando para estimar expresión es el siguiente:

* Un requisito para realizar este cálculo es que los reads mapeados se encuentren organizados por nombre y NO por coordenadas. De esta manera debes organizarlos por nombre utilizando samtools sort:

    `samtools sort -n -o mapped_sorted.bam accepted_hits.bam `

* Otro requisito es que los reads ordenados por nombre estén en formato .sam (esto hará mas rapido tu calculo)

    `samtools view –o mapped_sorted.sam mapped_sorted.bam ` 


*Ahora puedes correr htseq-count, para las siguientes opciones utiliza los valores: <br />
--stranded=no <br />
--idattr=gene_id <br />
*   La anotacion en gtf esta en la carpeta de anotaciones! <br />
<br />

**Ejercicio 4** <br />
Genera una tabla que contenga la información de expresión de todos los genes y todas las muestras utilizadas. Adjuntala como anexo a tu informe.
<br />
<br />
<br />




