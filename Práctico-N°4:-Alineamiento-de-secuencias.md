# INTRODUCCIÓN

En este práctico realizaremos el alineamiento de las secuencias que sé obtuvo en el práctico de pre-procesamiento. Estos datos corresponden a dos tipos celulares; células alfa (productoras de la hormona glucagón) y células beta (productoras de la hormona insulina). Utilizaremos tres replicas por cada tipo celular, por lo que debes recordar que analizaremos 6 set de datos (paired-end). 

El objetivo final de esta actividad es familiarizarse con el proceso de alineamiento secuencias basado en el análisis de calidad que se realizó en el práctico anterior. A la vez, esperamos que al final del práctico puedas realizar este tipo de análisis de manera independiente y conociendo la metodología detrás del análisis.

## Setting de anotaciones para realizar el alineamiento

En esta actividad realizaremos un mapeo de reads (que fueron pre-procesados en la actividad anterior) al genoma de referencia del pez zebra (zebrafish). El mapeo se realizará utilizando el programa `HiSat2`.

Para realizar este analisis debemos:
* Descargar las anotaciones de nuestro organismo en estudio
* Construir index de las anotaciones 
* Crear lista de sitios de unión de splicing

Esto pasos ya fueron realizados, por ende todo esta listo en nuestra estación de calculo, sin embargo revisaremos cada paso para que aprendas como configurar de cero tu setting (y no mueras en el intento cuando debas hacerlo sol@ 😛)


### Descargar las anotaciones de nuestro organismo en estudio

Las anotaciones serán obtenidas desde el sitio Ensembl (ensembl.org). Este es un proyecto manejado por el instituto europeo de bioinformática (EBI) que tiene como objetivo completar, manejar y ayudar a la visualización de los genomas anotados para vertebrados e invertebrados. Desde esta página se pueden descargar tanto los genomas completos como secuencias de genes específicos, variantes de splicing, secuencias de proteínas, y mucho más!!!.

* Para descargar las anotaciones de zebrafish debes ingresar al FTP de ensembl a través del siguiente [Link](http://www.ensembl.org/info/data/ftp/index.html) <br />
*    Para descargar la anotacion del genoma de zebrafish debes seleccionar el archivo DNA (FASTA) que corresponda al "primary_assembly" <br />
*    Para descargar el gene set debes seleccionar el archivo GTF <br />


**Ejercicio 1** <br />

* Explique detalladamente en que consiste un archivo GTF <br />
<br />


### Construcción de los índex para Hisat2 y archivo de uniones

Los index son una colección de archivos que terminan con .ht2 que contienen una representación compacta y estructurada de las secuencias FASTA y son utilizados para realizar el alineamiento. Para más información revisa [Acá](http://daehwankimlab.github.io/hisat2/main/)

* Revisa la sección del manual de hitsat2 asociada a la construcción de index accediendo a través del siguiente [hisat2-build index](http://daehwankimlab.github.io/hisat2/manual/)


* Los index se crean utilizando el siguiente comando base: <br />
`hisat2-build [options]* <reference_in> <ht2_base>`

En la estación ocupamos el nombre base: **Danio_rerio.GRCz11.dna.primary_assembly** <br />
OJO: Este es el nombre que deberás utilizar cuando llames los index en el comando de alineamiento de HiSat2 <br />

Por último, recuerda que las anotaciones se encuentran en el siguiente directorio de nuestra estación de cálculo:
> /home/Materiales_Magister/Annotation/ <br />
> Genomico: Danio_rerio.GRCz11.dna.primary_assembly.fa <br />
> GTF:  Danio_rerio.GRCz11.106.gtf <br />
<br />
<br />
* Construcción de archivo de uniones <br />
python hisat2_extract_splice_sites.py genes.gtf > splicesites.txt <br />
OJO: en este práctico el archivo de uniones se llama **Danio_rerio.GRCz11.106_splice_sites.txt**



## Alineamiento de secuencias pre-procesadas al genoma de zebrafish

Revisa el manual de HiSat2 en la terminal a través de su documentación (usando la opcion -h) o en el siguiente link [manual HiSat2](http://daehwankimlab.github.io/hisat2/manual/)

**Ejercicio 2.**

* En base a la información del manual, explica que parámetros se le están entregando en el siguiente script al programa para realizar el alineamiento:

```
hisat2 \
-x Danio_rerio.GRCz11.dna.primary_assembly
-1 R1_trimmed.fastq \
-2 R2_trimmed.fastq \
-S mapped_reads.sam \
-q --transcriptome-mapping-only \
--known-splicesite-infile splicesites.txt \
--transcriptome-mapping-only
```

* Modifica el comando incluido en el ejercicio anterior para realizar el alineamiento de nuestros reads pre-procesados. Cada set de datos se alinea por separado incluyendo read1 y read2 en cada cálculo.

* Explica los resultados del alineamiento en base al resumen que entrega el programa. Este resumen puedes encontrarlo en el archivo “Align_summary”. Genera una tabla comparativa con la información más importante. Además, explica a que corresponde cada uno de los archivos generados por HiSat2.








