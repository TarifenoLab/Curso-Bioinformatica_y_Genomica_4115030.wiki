El objetivo de este práctico es **familiarizarse como el formato FASTQ y manipular archivos de este tipo** utilizando herramientas bioinformáticas.  

Las secuencias que utilizaremos en este práctico corresponden a un “subset” de datos provenientes de muestras de pez zebra. A continuación te dejo las instrucciones para obtener los datos.

## Obtención de datos y setting the ambiente de trabajo

Los datos a utilizar corresponden a una secuenciación de tipo Paired-End con la plataforma illumina, en este práctico debes descrubrir más información sobre estos datos analizándolos.

Para obtener los datos, debes conectarte a la estación de cálculo de nuestro magister con la información de acceso que te será entregada por la profesora. 

**¿Cómo me conecto a la estación?**

* Abre un terminal y conectate utilizando el protocolo ssh

    `ssh user@152.74.15.46`

* Dirrección a los datos: "/home/Materiales_Magister/Data"

* Mueve por consola hasta la carpeta indicada arriba y copia a tu directorio los siguientes 2 archivos. Estos son un subset de secuencias fastq comprimidas en formato .gz

    R1_subset.fastq

    R2_subset.fastq

    **Nota: Utiliza el comando `cp` para realizar la copia de los archivos en una carpeta con nombre Data en tu drectorio (para crear una carpeta utiliza el comando `mkdir`)**



## Actividad 1. Manejo de archivos utilizando Unix

**Pista: Explora los archivos .fastq usando los comandos
`more` y `less`**

> **Ejercicios**
>
> 1. Cuantas líneas de texto se asocian a un read en los archivos R1_subset.fastq y
R2_subset.fastq?
> 2. Encuentra el primero y el último read de cada archivo
>
> 3. ¿Qué información contiene cada línea en el archivo Fastq? Investiga ya que debes ser capaz de describirla claramente
>

## Actividad 2. Manipulación de secuencias usando FASTX-toolkit

Ahora empezaremos a trabajar con herramientas bioinformaticas desarrolladas para analizar datos NGS especificamente. Para esto, debemos activiar un ambiente conda en nuestra estacion de calculo. Para eso, y como es primera vez que activaras un ambiente conda con esta cuenta, debes primero utilizar el siguiente comando:

`conda init`

Ahora, debes cerrar la terminarl y volver a conectarte de cero.

Una vez conectad@ debes activar el ambiente con:

`conda activate RNAseq`

En esta ocasión trabajaremos con un programa que permite realizar manejo de secuencias llamado `FASTX-toolkit`, tiene gran número de opciones de analisis las cuales debes descubrir durante este práctico. Desde acá en adelante, siempre que te mencione un programa debes irte al manual y revisar su funionamiento. La revisión y lectura amplia de los manuales te permitirán comprender el programa y aprender a usarlo.

> **Ejercicios**
>
> 1. Convertir usando FASTX-toolkit los archivos fastq (Read1 y Read2) en fasta
>
> 2. Contar cuantas líneas contiene cada archivo original y cuantas contiene el nuevo
archivo. **Pista: Googlea “count lines Unix” para hallar una forma de hacer esta parte del
ejercicio** 
>
> 3. Del pto anterior: ¿Cuántos reads contiene cada archivo? ¿Coincide con lo que
esperabas?
> 
> 4. Genere un gráfico de distribución de nucleótidos desde el archivo fastq
>
> 5. Modifique el nombre de los reads. Investigue qué opciones le entrega el programa
como alternativas de nombre.
>
> 6. Cambie las T de sus secuencias a U (de DNA a RNA)
>

##Actividad 3. Determinación de origen de las secuencias

Ahora utilizaremos un programa llamado `Fastq-Screen` que permite realizar un perfil de origend e las secuencias a traves de el mapeo rápido de los datos a diversos genomas de referencia.

> **Ejercicios**
>
> 1. Correr FASTQ-screen sobre ambas secuencias
>
> 2. Eran esperables los resultados obtenidos?
>

Una vez terminados los analisis realizaremos una exposición y discusión de resultados. De acuerdo a lo asignado por la profesora, debes poner los resultados que obtuviste en el siguiente ppt colaborativo: https://docs.google.com/presentation/d/1_Dqy7pErCbAufF3MLGMs0oiX0QHbsFEVRokxVdcNiIA/edit?usp=sharing


Ojo que este práctico no tiene asociada la confección de un informe. 

Saludos!