# INTRODUCCION

En este práctico realizaremos el análisis de expresión diferencial utilizando los archivos de conteo generados por HTSeq-count durante el práctico anterior. En este tipo de análisis, para cada gen, el conteo de expresión es normalizado y comparado entre condiciones para así estimar si existen cambios significativos. Realizaremos el análisis de expresión diferencial utilizando el software DESeq2.
El objetivo final de esta actividad es determinar el set de genes que se encuentran diferencialmente expresados en cada tipo celular. Adicionalmente, queremos que te familiarices con el programa DESeq2, el proceso de normalización de la expresión y el test estadístico.  

## Actividad 1. Estimación de expresión diferencial entre ambos tipos celulares

Realizaremos el test de expresión diferencial usando el paquete DESeq2 que corre en R. En este análisis realizaremos la normalización de los datos de expresión para llevarlos a una escala comparable y luego compararemos los datos agrupándolos por condición (alfa vs beta). Para simplificar el análisis, crea un directorio nuevo y pone todos los archivos de expresión en ese directorio (.count). Estos archivos pueden ser explorados con un editor de texto si los descargas a tu computador o por consola en la estación de cálculo. 

El paquete de R DESeq2 ha sido previamente instalado en el computador, sin embargo les dejo los scripts para instalarlo:

* Inicia R <br />
    `R`

* Debes instalar Bioconductor con un comando parecido al que dejo abajo. OJO: que este puede cambiar entre un año y otro, ya que las versiones se van actualizando. Entonces, es siempre seguro que revises la pagina de bioconductor para saber cmo instalarlo sin errores: https://www.bioconductor.org/install/ <br />

```r
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install(version = "3.21")
```
<br />


* Instala DESeq2 (es probable que falten otros paquetes requeridos por DESeq2, pero se instalarán solos en el proceso)

`> BiocManager::install("DESeq2")`<br />

<br />
Un ejemplo de los scripts y metadata que veremos a continuación se encuentra en /home/Materiales_Magister/basics_scripts <br />


<br />


Una vez en la consola de R debes cargar la librería “DESeq2” <br />

`>  library( "DESeq2" ) ` <br />

DESeq trabaja los datos en base al orden que se le asigne en un archivo denominado metadata. Este archivo contiene 3 columnas separadas por “Tab”, donde la primera columna corresponde al nombre de la muestra, la segunda columna al nombre del archivo y la tercera columna a la condición.  Debes incluir todas las muestras en este archivo de texto. Para cargarlo en R debes leerlo de la siguiente manera: <br />

`>  metadata <- read.delim(file="metadata.txt", header=TRUE) `

Una vez cargado el archivo metadata, debemos generar un dataset de expresión que pueda ser reconocido por DESeq2. Esto se genera utilizando la función “DESeqDataSetFromHTSeqCount” de DESeq2. <br />

`> ddsHTseq <-  DESeqDataSetFromHTSeqCount(metadata, "/directorio/a/archivos/.count/", design=~ Condition)`

Para la comparación debemos definir que muestra tomaremos como basal. Esto quiere decir cual ocuparemos como referencia de comparación. En el caso de tener dos set de datos donde uno sea el control y otro el tratamiento, lo más lógico es definir como basal la condición control. En nuestro caso como son dos tipos celulares podemos elegir cualquiera de los dos como basal. En el script de abajo se definió como basal a la condición beta. Esto quiere decir que los genes “Upregulados” serán aquellos mayormente expresados en células beta y los “Downregulados” serán aquellos mayormente expresados en células alfa. <br />

`> ddsHTseq$Condition <- relevel(ddsHTseq$Condition, 'Beta')`

Ahora podemos realizar el test de expresión diferencial! Este cálculo puede tomar unos minutos, sigue el avance de tu cálculo leyendo los resultados que se imprimen en la consola

`> ddsHTseq <- DESeq(ddsHTseq)`

Visualiza los resultados del test de expresión diferencia (Nota: el valor de significancia (alpha) se encuentra por defecto seteado a menor o igual a 0.1) <br />

`> res <- results(ddsHTseq, cooksCutoff=FALSE )`


Crea una tabla con los resultados  <br />

`> write.table(res, file="DEtest.txt")`


Ordena los resultados en base al valor de p ajustado (FDR) <br />

`> resOrdered <- res[order(res$padj), ]`


Crea una tabla con los resultados <br />

`> write.table(resOrdered, file="resOrdered.txt")`


Obtiene la cuenta normalizada y la cuenta sin normalizar y escríbelos en una tabla. <br />

`> Normalized_count <- counts(ddsHTseq, normalized=TRUE)` <br />
`> write.table(Normalized_count, file="Normalized_count.txt")` <br />
`> raw_count <- counts(ddsHTseq, normalized=FALSE)` <br />
`> write.table(raw, file="raw_count.txt")` <br />


La normalización se realiza de acuerdo a un valor calculado que se denomina “size factor”. Si quieres conocerlo debes usar la función “sizeFactor”. <br />

`> sizeFactors( ddsHTseq )`

Para realizar una visualización global del análisis de expresión diferencial podemos graficar la media de expresión (MeanBase) y el ratio de expresión (Log2FC) en un gráfico denominado MAplot. <br />

`> pdf(file="plot_MAplot.pdf") #Crea un archive pdf para alojar el gráfico` <br />
`> plotMA(resOrdered, main='Beta_vs_Alpha', ylim=c(-15,15))` <br />
`> dev.off() #cierra el archivo pdf` <br />




> **Ejercicio 1**

> Abrir con excel el archivo Detest.txt e identificar cuáles son los 3 genes mayormente expresados en cada tipo celular. Comentar de la biología detrás de estos genes buscando información en literatura. Identificar en el gráfico MAplot (de manera aproximada) donde se encuentran estos genes.


***



