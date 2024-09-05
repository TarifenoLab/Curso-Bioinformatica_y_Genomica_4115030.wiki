# Introducción
En este práctico realizaremos pre-procesamiento de las secuencias que analizamos su calidad con FASTQC el práctico pasado.  Recuerda que estos datos corresponden a dos tipos celulares; células alfa (productoras de la hormona glucagón) y células beta (productoras de la hormona insulina). <b />

El objetivo final de esta actividad es familiarizarse con el pre-procesamiento de secuencias basado en el análisis de calidad que se realizó en el práctico anterior. A la vez, esperamos que al final del práctico puedas realizar este tipo de análisis de manera independiente y conociendo la metodología detrás del análisis.

## Filtrado y _Trimming_ de secuencias

En esta parte realizaremos edición de las secuencias (o reads) con el programa CutAdapt. Este programa encuentra y remueve adaptadores, primers contaminantes, secuencias poly-A y otros tipos de secuencias no deseadas desde nuestros reads.

Para familiarizarte con este programa revisa su descripción y documentación en el siguiente link [Manual CutAdapt](http://cutadapt.readthedocs.io/en/stable/index.html) 



**Revisa con atención las secciones:** <br />
*    Removing adapter<br />
*    Modifying reads<br />
*    Filtering reads<br />


> **Ejercicio 1** <br />
> *    De acuerdo a la documentación de CutAdapt explique con sus palabras los siguientes conceptos o funciones:
> *    Anchored 3’ Adapter
> *    Anchored 5’ Adapter
> *    Error tolerance (y explique cómo se calcula)
> *    Unconditional Base removal
> *    Read Shortening
> *    --minimum-length (explique que realiza esta función y como puede utilizarse)
> *    Describa la secuencia de este adaptador “YAGTTA{8}TTCGA”
>
>
> Basado en la documentación del software Cutadapt, y combinando con la lista de modificaciones que confeccionaste en el práctico anterior, genera tu script para modificar el set de datos (realiza esta acción para cada read). 
> _Pista: Si identificas presencia de adaptadores en tus secuencias buscar las secuencias de estos adaptadores e incorporarlas en tu script_<br />
> _Acá de dejo una pagina web como insumo para que conozcas las secuencias de los adaptadores de casi todos los protocolos existentes de preparacion de librerias [TeichLab](https://github.com/Teichlab/scg_lib_structs)_<br />


Para correr CutAdapt debes emplear el siguiente orden de uso: <br />

`cutadapt [opciones] –o output.fastq input.fastq  ` <br />

**Importante:**<br />
*    Lleva a cabo el procesamiento **manteniendo ambos reads sincronizados** (revisa la sección Trimming paired-end reads)
*    Además, elimina aquellos reads que sean más pequeños que 35 nucleótidos (al menos).

En general la modificación de los reads sigue el siguiente orden: <br />
*	Unconditional base removal with --cut 
*	Quality trimming (-q) 
*	Adapter trimming (-a, -b, -g and uppercase versions) 
*	Read shortening (--length) 
*	N-end trimming (--trim-n) 
*	Length tag modification (--length-tag) 
*	Read name suffix removal (--strip-suffix) 
*	Addition of prefix and suffix to read name (-x/--prefix and -y/--suffix) <br />


Ejemplo de script para eliminar adaptadores de manera sincronizada en paired-end reads: 

`cutadapt [options] -o out.1.fastq -p out.2.fastq reads.1.fastq reads.2.fastq`

A este debes incorporar las opciones de pre-procesamiento.<br />

> Ejercicio 2.
>
> *    Corre FastQC nuevamente utilizando los reads que acabas de procesar 
> *    Compara las estadísticas entre antes y después de procesar
> *    Genera una tabla comparativa de ambos análisis y explica brevemente que parámetros cambiaron con respecto a las secuencias originales (explicar, no listar …porfis)
>
> Ejercicio 3.
>
> Revisa el manual de los siguientes programas que también han sido creados para procesar secuencias:
> *    Trimmomatics 
> *    NGS QC Toolkit 
> *    FASTX-Toolkit
>
> Genera una tabla comparativa de las opciones de modificación que ofrecen estas herramientas

Recuerda documentar TODOS tus resultados y discutirlos, estos deben ser incorporados en el informe asociado al módulo RNAseq. Puedes encontrar las instrucciones del práctico en canvas.

 


