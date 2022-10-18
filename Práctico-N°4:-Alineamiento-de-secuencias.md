# INTRODUCCIÓN

En este práctico realizaremos el alineamiento de las secuencias que sé obtuvo en el práctico de pre-procesamiento. Estos datos corresponden a dos tipos celulares; células alfa (productoras de la hormona glucagón) y células beta (productoras de la hormona insulina). Utilizaremos tres replicas por cada tipo celular, por lo que debes recordar que analizaremos 6 set de datos (paired-end). 

El objetivo final de esta actividad es familiarizarse con el proceso de alineamiento secuencias basado en el análisis de calidad que se realizó en el práctico anterior. A la vez, esperamos que al final del práctico puedas realizar este tipo de análisis de manera independiente y conociendo la metodología detrás del análisis.

## Setting de programas y anotaciones para realizar el alineamiento

En esta actividad realizaremos un mapeo de reads (que fueron pre-procesados en la actividad anterior) al genoma de referencia del pez zebra (zebrafish). El mapeo se realizará utilizando el programa `HiSat2`.

Para realizar este analisis debemos:
* Descargar las anotaciones de nuestro organismo en estudio
* Descargar e instalar los programas `HiSat2`, `Bowtie2` y `Samtools`
* Construir index de las anotaciones para el programa bowtie

