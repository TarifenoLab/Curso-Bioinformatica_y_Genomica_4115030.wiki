El objetivo de este práctico es **familiarizarse como el formato FASTQ y manipular archivos de este tipo** utilizando herramientas bioinformáticas.  

Las secuencias que utilizaremos en este práctico corresponden a un “subset” de datos provenientes de muestras **incognita**. A continuación te dejo las instrucciones para obtener los datos.

### Nota
Una vez terminados los analisis realizaremos una exposición y discusión de resultados. De acuerdo a lo asignado por la profesora, debes poner los resultados que obtuviste en el siguiente ppt colaborativo: https://docs.google.com/presentation/d/1xt2Lgjs9ycn4vFp-ioqiDWBkdIvfsjET1bOXeaOuLLg/edit?usp=sharing

**Ojo que este práctico no tiene asociada la confección de un informe.** 




## Obtención de datos y setting the ambiente de trabajo

Los datos a utilizar corresponden a una secuenciación de tipo Paired-End con la plataforma illumina, en este práctico debes descrubrir más información sobre estos datos analizándolos.

###  Instrucciones de conexión a la estación de cálculo

Como ya debes saber, nuestro programa tiene una estación de cálculo dedicada a docencia que te servirá para pilotear un análisis con un subset de datos reales. La estación se encuentra alojada en el departamento de bioquímica y biología molecular, por ende, trabajaremos de manera remota con ella.

Para obtener los datos, debes conectarte a la estación con la información de acceso que sigue. 

**Datos de conexión**

Para que puedas acceder, he creado una cuenta para ti. Salvo que te lo indique, tu usuario de conexión se compone de la primera letra de tu nombre y tu primer apellido completo. 

_Ejemplo: si te llamas Alanina Tarisal entonces tu usuario será **atarisal** (todo en minúscula y sin caracteres especiales ñ=n)._

El password o contraseña de conexión es lo mismo que tu usuario. 
 <br />
 <br />

**¿Cómo me conecto a la estación?**

* Abre un terminal y conectate utilizando el protocolo ssh

    `ssh user@152.74.15.46`

* Dirrección a los datos: "/home/Materiales_Curso"
* Crea una carpeta para copiar los datos que utilizaremos en las distintas etapas del curso. \
   `mkdir Data` \
   `cd Data` #ingresa a la carpeta  <br />

* Muévete por consola hasta la carpeta indicada arriba y copia a tu directorio llamado Data los siguientes 2 archivos. Estos son un subset de secuencias fastq

    R1_subset.fastq

    R2_subset.fastq

    **Nota: Utiliza el comando `cp` para realizar la copia de los archivos.

    **Nota2: Jamás trabajes directamente sobre los datos en la carpeta Materiales_Curso, arriegas sobreescribirlos y atrasar el trabajos de tus compañer@s



## Actividad 1. Manejo de archivos utilizando Unix

Partiremos desde lo más básico: crear carpetas, mover archivos y explorarlos “a mano”.

**Pista: Explora los archivos .fastq usando los comandos
`more` y `less`**

> **Ejercicios**
>
>1. Cuantas líneas de texto se asocian a un read en los archivos R1_subset.fastq y
R2_subset.fastq?
>
>2. ¿Qué información contiene cada línea en el archivo Fastq? Investiga ya que debes ser capaz de describirla claramente     
>
>1. ¿Qué nombre tiene el primer y ultimo read en cada archivo
>
> 4. Indiqué el tile y coordenadas del cluster del primer y último fragmento secuenciado en sus datos.
>
<br />

## Actividad 2. Manipulación de secuencias usando FASTX-toolkit

Ahora empezaremos a trabajar con herramientas bioinformáticas desarrolladas para analizar datos NGS específicamente. 

**!!INFO IMPORTANTE¡¡**
La mayoría de los programas que utilizaremos se encuentran instalados bajo un ambiente conda, para acceder a ellos debes activar el ambiente. Fastx-toolkit se encuentra en un ambiente llamado “RNAseq” para activarlo debes escribir los siguientes comandos en tu terminal (que se encuentra conectada a la estación de cálculo).

Para empezar, y como es primera vez que activaras un ambiente conda con esta cuenta, debes primero utilizar el siguiente comando:

`/usr/local/miniconda3/bin/conda init`

Ahora, debes cerrar la terminal y **volver a conectarte de cero**.

Una vez conectad@ debes activar el ambiente con:

`conda activate RNAseq`

Si el ambiente ha sido activado correctamente, entonces tu terminal mostrará el nombre del ambiente entre paréntesis.

Para cerrar el ambiente, una vez que hayas terminado de trabajar o necesites desconectar debes utilizar el siguiente comando:

`conda deactivate`



En esta ocasión trabajaremos con un programa que permite realizar manejo de secuencias llamado `FASTX-toolkit`, tiene un gran número de opciones de análisis las cuales debes descubrir durante este práctico. Desde acá en adelante, siempre que te mencione un programa debes irte al manual y revisar su funcionamiento. La revisión y lectura amplia de los manuales te permitirán comprender el programa y aprender a usarlo.

> **Ejercicios**
>
> 1. Convertir usando FASTX-toolkit los archivos fastq (Read1 y Read2) en fasta
>
> 2. Contar cuántas líneas contiene cada archivo original y cuántas contiene el nuevo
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

## Actividad 3. Determinación de origen de las secuencias

Ahora utilizaremos un programa llamado `Fastq-Screen` que permite realizar un perfil de origen de las secuencias (osea, saber desde que organismo provienen las secuencias) a través del mapeo rápido de los datos a diversos genomas de referencia. Ojo, que a este nivel también puedes obtener información sobre contaminación de la muestra con otro organismo.

**Pistas**
* Revise la documentación del programa Fastq-Screen (https://stevenwingett.github.io/FastQ-Screen/)
* No te preocupes por el archivo de configuración, este ya está listo y con los genomas de referencia cargados. 
* Este análisis puede tomar un rato, por esta razón, averigua como correr el análisis, lanzalo (revisa la instrucción de abajo antes de hacerlo) y luego revisa la documentación para darle sentido a tus resultados.



> **Ejercicios**
>
> 1. Crea una carpeta para almacenar en esta carpeta los resultados. Por ejemplo, usando el siguiente comando:
> `mkdir fastq_screen`
> `cd fastq_screen/`
> 2. Correr FASTQ-screen sobre ambas secuencias
>
> 3. Mueve los resultados del análisis a tu computador usando scp
> `scp user@152.74.15.46:/home/user/fastq_screen/* .`
>
> 4. Analiza los resultados en tu computador. ¿Qué origen biológico tienen tus datos? ¿A qué refiere cada categoría en el gráfico?
>

No olvides plantear tus consultas en la sección de discusión...Saludos!