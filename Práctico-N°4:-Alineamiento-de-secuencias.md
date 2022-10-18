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


**Ejercicio 1 **
* Explique detalladamente en que consiste un archivo GTF


### Descargar e instalar los programas

HiSat2 es un alineador rápido que toma en cuenta las uniones de splicing, por lo que ha sido diseñado especialmente para analizar secuencias de RNA-sequencing. Es asistido por Bowtie2, otro programa alineador que le permite ser más rápido y se encarga de alinear los reads que no caen en uniones de splicing. Además, ambos programas requieren de Samtools que le permite manejar los archivos de mapeo en formato SAM o BAM. 

Los programas mencionados anteriormente son ofrecidos como paquetes binarios que pueden ser descargados, descomprimidos y utilizados. Acá te dejo los links a los manuales para que revises de ellos, y te familiarices con su funcionamiento.


### Construcción de los índex para Bowtie2 

Los index para bowtie son una colección de archivos que terminan con .bt2 que contienen una representación compacta y estructurada de las secuencias FASTA. Estos index pueden ser utilizados por los alineadores Bowtie2 o Tophat para mapear secuencias al genoma de referencia.

* Revisa la sección del manual de Bowtie2 asociada a la construcción de index accediendo a través del siguiente [link_index](https://bowtie-bio.sourceforge.net/bowtie2/manual.shtml#the-bowtie2-build-indexer)

* Los index se crean utilizando el siguiente comando base:
`bowtie2-build [options]* <reference_in> <bt2_base>`

En la estación ocupamos el nombre base: **Danio_rerio.GRCz11.dna.primary_assembly** <br />
OJO: Este es el nombre que deberás utilizar cuando llames los index en el comando de alineamiento de HiSat2 <br />

Por último, recuerda que las anotaciones se encuentran en el siguiente directorio de nuestra estación de cálculo:
> /home/Materiales_Magister/Annotation/
> Genomico: Danio_rerio.GRCz11.dna.primary_assembly.fa
> GTF:  Danio_rerio.GRCz11.106.gtf <br />


## Alineamiento de secuencias pre-procesadas al genoma de zebrafish

Revisa el manual de HiSat3 en la terminal a través de su documentación (usando la opcion -h) o en el siguiente link [manual HiSat2](http://daehwankimlab.github.io/hisat2/manual/)

**Ejercicio 2.**

* En base a la información del manual, explica que parámetros se le están entregando en el siguiente script al programa para realizar el alineamiento:

```
           Hisat2 --GTF Danio_rerio.GRCz10.90.gtf \
           --transcriptome-index Danio_rerio.GRCz10.90 \
           -o "tophat_out" --no-novel-juncs \
           --transcriptome-only --no-coverage-search \
           Danio_rerio.GRCz10.dna.toplevel \
           R1_trimmed.fastq \
           R2_trimmed.fastq
```

* Modifica el comando incluido en el ejercicio anterior para realizar el alineamiento de nuestros reads pre-procesados. Cada set de datos se alinea por separado incluyendo read1 y read2 en cada cálculo.

* Explica los resultados del alineamiento en base al resumen que entrega el programa. Este resumen puedes encontrarlo en el archivo “Align_summary”. Genera una tabla comparativa con la información más importante. Además, explica a que corresponde cada uno de los archivos generados por HiSat2.








