# INTRODUCCIÓN

En este práctico realizaremos el análisis de secuencias obtenidas desde un experimento de RNA-sequencing. El estudio de donde se obtuvieron las secuencias se enfoca en identificar genes expresados específicamente en los diferentes tipos celulares del páncreas en el modelo animal pez cebra. El set de datos se encuentra disponible en el repositorio Gene Expression Omnibus (GEO) proyecto número GSE149081. Sin embargo, ustedes podrán encontrarlo en el directorio `/home/Materiales_Curso/Data_RNAseq` de nuestra estación de cómputo.
En este práctico se utilizará un subset de datos correspondientes a celulas pancreaticas endocrinas provenientes de animales wild-type y mutantes para el factor de transcripción Pax6b. Utilizaremos tres réplicas por cada tipo celular, por lo que esta vez analizaremos 6 sets de datos del tipo **Paired-End**.

El **_objetivo final_** de esta actividad es realizar un informe de la calidad de los datos procesados y proponer una serie de modificaciones en los reads para mejorar/corregir su calidad global.

Las actividades realizadas desde hoy serán incluidas en un solo informe asociado al módulo de RNA-seq. Los resultados serán discutidos en clase utilizando el ppt colaborativo que encontrarán en el siguiente Link: <br />
[PPT colaborativo](https://docs.google.com/presentation/d/1MHL3N8V4S7amSoAlNC3wo0_cMoCgJkYEf6PqwatC4h4/edit?usp=sharing)

## ANTES DE EMPEZAR

Copia los siguientes datos sin procesar que encontrarás en el directorio `/home/Materiales_Curso/Data_RNAseq`

Los datos a copiar son:

> MUT1-Pax6b_R1_subset.fastq.gz <br />
> MUT1-Pax6b_R2_subset.fastq.gz <br />
> MUT2-Pax6b_R1_subset.fastq.gz <br />
> MUT2-Pax6b_R2_subset.fastq.gz <br />
> MUT3-Pax6b_R1_subset.fastq.gz <br />
> MUT3-Pax6b_R2_subset.fastq.gz <br />
> WT1_Pax6_R1_subset.fastq.gz <br />
> WT1_Pax6_R2_subset.fastq.gz <br />
> WT2_Pax6b_R1_subset.fastq.gz <br />
> WT2_Pax6b_R2_subset.fastq.gz <br />
> WT3_Pax6b_R1_subset.fastq.gz <br />
> WT3_Pax6b_R2_subset.fastq.gz <br />


## Actividad 1. Estimación del origen de secuencia

Para evaluar que las nuestras secuencias salidas fresquitas del secuenciador no se encuentran contaminadas con material proveniente de otro organismo, realiza un screening de estas usando FASTQ-Screen

>
> **Ejercicio** <br />
> Realiza el análisis con FASTQ_Screen y de acuerdo con los resultados obtenidos discute si existe presencia de contaminantes en la muestra. <br />
>

## Actividad 2. Estimación general de la calidad de las secuencias (QC)

Para esta parte usaremos el programa FASTQC que nos proporcionará un reporte de calidad global. Este reporte nos mostrará si existe algún problema inicial con las secuencias, que pudo ser originado tanto durante la preparación de las librerías como posteriormente en el proceso de secuenciado.

FASTQC acepta como input secuencias en el formato de “.fastq”, “.bam” o “.sam” y genera gráficos para mostrar varios parámetros de calidad.

Para familiarizarte con este programa realiza las siguientes actividades:

>
> **Ejercicio** <br />
> Entra a la página de FASTQC y revisa como se ve el reporte de una BUENA y una MALA secuenciación 🧐🧐 <br />
> Revisa la documentación de este programa tipiando el siguiente comando `fastqc -h` <br />
> 

Para generar un reporte de calidad de nuestras secuencias, solo se debe proveer el nombre de cada archivo separado por un espacio como argumento: `fastqc [Opciones] Input1 Input2`

Como resultado de este análisis se generará, en el directorio especificado, los archivos de salida. Entre estos se genera un reporte global fastqc_report.html por cada archivo. Para poder explorar el reporte, **debe copiar los resultados obtenidos en tu computador** y luego, abrir el archivo revisa los parámetros que se encuentran en el costado izquierdo del menú para analizar una a una las estadísticas de calidad entregadas por este análisis. Revisa la documentación para cada módulo de FastQC en el siguiente [Links_documentación_FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/3%20Analysis%20Modules/)


> 
> **Ejercicio** <br />
> Realiza un reporte de calidad explicando los resultados obtenidos 🤓🤓 <br />
> Genera una lista con todas las posibles modificaciones a hacer tanto para el Read1 como el Read2 de cada uno de los datos incluidos en esta actividad. <br />
>











