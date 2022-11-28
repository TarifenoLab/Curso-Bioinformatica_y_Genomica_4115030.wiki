# INTRODUCCION

En este práctico realizaremos ensamble de novo de secuencias obtenidas desde un experimento de RNA-sequencing.  Como data utilizaremos uno de los tipos celulares con los que trabajamos en las clases pasadas (puedes elegir entre Alpha o Beta).

El objetivo final de esta práctica que familiarizarse con la técnica de ensamble de novo, lo programas utilizados en esta área y los análisis posteriores al ensamble.

## Actividad 1. Ensamble de novo con Trinity

Realizaremos el ensamble utilizando el programa Trinity. Este programa se encuentra bien documentado y podemos revisar su página Wiki en el siguiente [link_trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) 

### Realizar el ensamble de novo con Trinity

En esta actividad utilizaremos el programa ‘Trinity’ que nos permite ensamblar el transcriptoma por medio de la combinación de 3 algoritmos; Inchworm, chrysalis y butterfly. 

* Revise el manual de Trinity y construya un script que le permita realizar el ensamble utilizando sus datos pre-procesados. Debido a la limitación de recursos computacionales no exceda los requerimientos de –max_memory 10G
 
* Trinity se encuentra en la PATH /usr/local/src/trinityrnaseq-v2.13.2/ <br />

* Para correr Trinity hazlo como lo hemos hecho para otros programas: <br />

1. Generar un script bash <br />
2. Hacer el script ejecutable <br />
3. Lanzarlo usando nohup y NO TE OLVIDES de general el archivo .log (esto te permitirá que el script siga corriendo luego de cerrar la sección) Ej. nohup ./my_script.sh > my_script.log & <br />

* Con respecto a los datos, trataremos todas las replicas como una sola muestra. Esto quiere decir que entregaremos como input las 3 réplicas. Esto se realiza listando los archivos de cada read (para las opciones --left y --right) separados por comas. <br />

* Con respecto al tipo de librería, estas son **unstranded** <br />

`Recuerda que para realizar ensamble de novo se requiere que los datos sean pre-procesados de manera rigurosa. En una situacion real, el pre-procesamiento de los datos debe ser perfecto o cercano a eso`

> Ejercicio 2. <br />
> a) Incluya el script utilizado y la explicación de cada parámetro. <br />
> b) Indique el número de contigs obtenidos, genes e isoformas. <br />

## Actividad 2. Estimación de la calidad del ensamble <br />

En esta actividad examinaremos la calidad del ensamble (.fasta) obtenido en la actividad 1.  <br />

Existen al menos 7 maneras de estimar calidad del ensamble, entre estas se encuentra: <br />
1) Representación de los reads en el ensamble <br />
2) N50 <br />
3) ExN50 <br /> 
Nota: en el calculo de ExN50 utiliza el modo de estimación de abundancia basado en alineamiento RSEM

> Ejercicio 3. <br />
> a)	Revise el siguiente link y realice el cálculo de las tres métricas. https://github.com/trinityrnaseq/trinityrnaseq/wiki/Transcriptome-Assembly-Quality-Assessment <br />
> b) Incluya los scripts utilizados y resultados obtenidos. <br />
> c) Explique sus resultados y concluya con base a estos de la calidad de su ensamble. <br />


