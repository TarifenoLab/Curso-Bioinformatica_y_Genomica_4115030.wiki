# INTRODUCCION

En este práctico realizaremos el análisis de expresión diferencial utilizando los archivos de conteo generados por HTSeq-count durante el práctico anterior. En este tipo de análisis, para cada gen, el conteo de expresión es normalizado y comparado entre condiciones para así estimar si existen cambios significativos. Realizaremos el análisis de expresión diferencial utilizando el software DESeq2.
El objetivo final de esta actividad es determinar el set de genes que se encuentran diferencialmente expresados en cada tipo celular. Adicionalmente, queremos que te familiarices con el programa DESeq2, el proceso de normalización de la expresión y el test estadístico.  

## Actividad 1. Estimación de expresión diferencial entre ambos tipos celulares

Realizaremos el test de expresión diferencial usando el paquete DESeq2 que corre en R. En este análisis realizaremos la normalización de los datos de expresión para llevarlos a una escala comparable y luego compararemos los datos agrupándolos por condición (alfa vs beta). Para simplificar el análisis, crea un directorio nuevo y pone todos los archivos de expresión en ese directorio (.count). Estos archivos pueden ser explorados con un editor de texto si los descargas a tu computador o por consola en la estación de cálculo. 

El paquete de R DESeq2 ha sido previamente instalado en el computador, sin embargo les dejo los scripts para instalarlo:

* Inicia R
    `R`

* Instala DESeq2 (es probable que falten otros paquetes requeridos por DESeq2, pero se instalarán solos en el proceso)
`> source("http://bioconductor.org/biocLite.R")`
`> biocLite('DESeq2')`

Antes de cualquier cosa, revisa el manual de usuarios de DESeq2. Revisa el método de normalización de datos, y las opciones que puedes modificar cuando se trabaja con un número de réplicas reducida.
Link: (https://bioconductor.org/packages/release/bioc/vignettes/DESeq2/inst/doc/DESeq2.html)


Si estás trabajando con Linux, Puedes utilizar Rstudio conectándote remotamente. RStudio te permite trabajar en R con una interfase grafica :D 

Puedes conectarte remotamente a RStudio abriendo un navegador y buscando la siguiente dirección:
 	http://152.74.15.46:8787

 	Se abrirá una ventana emergente y tendrás que poner los datos de tu cuenta que utilizas para conectarte a Trylobytes

 	Los Scripts que se listan abajo se encuentran también en el directorio /home/Scripts/pipeline_DESEq2_basic.R Copia este archivo a tu directorio y luego ábrelo en Rstudio.

 	NO OLVIDES REVISAR cada una de las líneas de este script y ASEGURARTE de entender lo que hace cada línea. Esto asegurará que obtengas los resultados correctos.











Si no estas trabajando con Linux, no hay problema!...podemos trabajar por consola usando los scripts listados más abajo y que tbn encontrarás en el archivo /home/Scripts/pipeline_DESEq2_basic.R … Asegurate de copiar este archivo a tu directorio

Realizar el cálculo de expresión diferencial siguiendo los siguientes comandos:
 	Inicia R
$ R

#Una vez en la consola de R o trabajando con Rstudio debes cargar la librería “DESeq2”
>  library( "DESeq2" )

#DESeq trabaja los datos en base al orden que se le asigne en un archivo denominado metadata. Este archivo contiene 3 columnas separadas por “Tab”, donde la primera columna corresponde al nombre de la muestra, la segunda columna al nombre del archivo y la tercera columna a la condición.  Debes incluir todas las muestras en este archivo de texto. Para cargarlo en R debes leerlo de la siguiente manera:
>  metadata <- read.delim(file="metadata.txt", header=TRUE) 


#Una vez cargado el archivo metadata, debemos generar un dataset de expresión que pueda ser reconocido por DESeq2. Esto se genera utilizando la función “DESeqDataSetFromHTSeqCount” de DESeq2.
> ddsHTseq <-  DESeqDataSetFromHTSeqCount(metadata,               "/dirección/directorio/de/cuentas/", design=~ Condition)

#Para la comparación debemos definir que muestra tomaremos como basal. Esto quiere decir cual ocuparemos como referencia de comparación. En el caso de tener dos set de datos donde uno sea el control y otro el tratamiento, lo más lógico es definir como basal la condición control. En nuestro caso como son dos tipos celulares podemos elegir cualquiera de los dos como basal. En el script de abajo se definió como basal a la condición beta. Esto quiere decir que los genes “Upregulados” serán aquellos mayormente expresados en células beta y los “Downregulados” serán aquellos mayormente expresados en células alfa.

> ddsHTseq$Condition <- relevel(ddsHTseq$Condition, 'Beta')

#Ahora podemos realizar el test de expresión diferencial! Este cálculo puede tomar unos minutos, sigue el avance de tu cálculo leyendo los resultados que se imprimen en la consola

> ddsHTseq <- DESeq(ddsHTseq)

#Visualiza los resultados del test de expresión diferencia (Nota: el valor de significancia (alpha) se encuentra por defecto seteado a menor o igual a 0.1)
> res <- results(ddsHTseq, cooksCutoff=FALSE )


#crea una tabla con los resultados 

> write.table(res, file="DEtest.txt")

#Ordena los resultados en base al valor de p ajustado (FDR)
> resOrdered <- res[order(res$padj), ]


#crea una tabla con los resultados 

> write.table(resOrdered, file="resOrdered.txt")

#Obtiene la cuenta normalizada y la cuenta sin normalizar y escríbelos en una tabla.
> Normalized_count <- counts(ddsHTseq, normalized=TRUE)

> write.table(Normalized_count, file="Normalized_count.txt")

> raw_count <- counts(ddsHTseq, normalized=FALSE)

> write.table(raw, file="raw_count.txt")


#La normalización se realiza de acuerdo a un valor calculado que se denomina “size factor”. Si quieres conocerlo debes usar la función “sizeFactor”.
> sizeFactors( ddsHTseq )



#Para realizar una visualización global del análisis de expresión diferencial podemos graficar la media de expresión (MeanBase) y el ratio de expresión (Log2FC) en un gráfico denominado MAplot.
> pdf(file="plot_MAplot.pdf") #Crea un archive pdf para alojar el gráfico

> plotMA(resOrdered, main='Beta_vs_Alpha', ylim=c(-15,15))

> dev.off() #cierra el archivo pdf







Ejercicio 1

 	Abrir con excel el archivo Detest.txt e identificar cuáles son los 3 genes mayormente expresados en cada tipo celular. Comentar de la biología detrás de estos genes buscando información en literatura. Identificar en el gráfico MAplot (de manera aproximada) donde se encuentran estos genes.




