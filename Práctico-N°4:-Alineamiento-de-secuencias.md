# INTRODUCCIÓN

En este práctico realizaremos el alineamiento de las secuencias que sé obtuvo en el práctico de pre-procesamiento. Estos datos corresponden a dos tipos celulares; células alfa (productoras de la hormona glucagón) y células beta (productoras de la hormona insulina). Utilizaremos tres replicas por cada tipo celular, por lo que debes recordar que analizaremos 6 set de datos (paired-end). 

El objetivo final de esta actividad es familiarizarse con el proceso de alineamiento secuencias basado en el análisis de calidad que se realizó en el práctico anterior. A la vez, esperamos que al final del práctico puedas realizar este tipo de análisis de manera independiente y conociendo la metodología detrás del análisis.

## Setting de programas y anotaciones para realizar el alineamiento

En esta actividad realizaremos un mapeo de reads (que fueron pre-procesados en la actividad anterior) al genoma de referencia del pez zebra (zebrafish). El mapeo se realizará utilizando el programa `HiSat2`.

Para realizar este analisis debemos:
* Descargar las anotaciones de nuestro organismo en estudio
* Descargar e instalar los programas `HiSat2`, `Bowtie2` y `Samtools`
* Construir index de las anotaciones para el programa bowtie

Esto pasos ya fueron realizados, por ende todo esta listo en nuestra estación de calculo, sin embargo revisaremos cada paso para que aprendas como configurar de cero tu setting (y no mueras en el intento cuando debas hacerlo sol@ 😛)

### Descargar las anotaciones de nuestro organismo en estudio

Las anotaciones serán obtenidas desde el sitio Ensembl (ensembl.org). Este es un proyecto manejado por el instituto europeo de bioinformática (EBI) que tiene como objetivo completar, manejar y ayudar a la visualización de los genomas anotados para vertebrados e invertebrados. Desde esta página se pueden descargar tanto los genomas completos como secuencias de genes específicos, variantes de splicing, secuencias de proteínas, y mucho más!!!.

* Para descargar las anotaciones de zebrafish debes ingresar al FTP de ensembl a través del siguiente [Link](http://www.ensembl.org/info/data/ftp/index.html) <br />
*    Para descargar la anotacion del genoma de zebrafish debes seleccionar el archivo DNA (FASTA) <br />
*    Para descargar el gene set debes seleccionar el archivo GTF <br />


> **Ejercicio 1. ** <br />
> Explique detalladamente en que consiste un archivo GTF






