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



## 


conda activate RNAseq
