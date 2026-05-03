# Más Allá del Boxplot: Visualización de Datos en R

Históricamente, antes del desarrollo de las computadoras, los boxplots han sido la herramienta estándar para visualizar la distribución de variables numéricas ya que tenían muchas ventajas: 
* Eran sencillos de dibujar a mano.
* Con pocos parámetros podíamos caracterizar bien las distribuciones de datos.

Hoy en día, con todas las herramientas de visualización de datos que tenemos a nuestro alcance, seguir usando boxplots simplemente por el hecho de que se han estado utilizando siempre deja de tener sentido. En [este artículo](https://nightingaledvs.com/ive-stopped-using-box-plots-should-you/), Nick Desbarats nos habla de sus limitaciones. 

## Límites del boxplot
Un boxplot reduce la riqueza de los datos a solo 5 números. Esto significa que distribuciones drásticamente diferentes (como una campana de Gauss normal y una distribución bimodal con dos picos pronunciados) pueden producir el **mismo y exacto boxplot**. 

Cuando estamos resolviendo problemas reales, no siempre nos vamos a encontrar con distribuciones normales donde el boxplot hace una buena caracterización de los datos. La realidad actual es mucho más compleja.

## Sobre este Proyecto
Este proyecto contiene un ejercicio práctico en R (Jupyter Notebook) que demuestra las debilidades del boxplot y propone 4 alternativas modernas para análisis exploratorio de datos (EDA).

A continuación, se muestra el resultado de aplicar las diferentes alternativas en un solo gráfico (el *Raincloud Plot*), el cual permite observar la densidad, la estadística resumen y los datos crudos en una sola gráfica sin perder información. Con la potencia de cálculo de hoy en día no hace falta autolimitarse a la hora de visualizar nuestros datos. 

![Raincloud Plot comparando la distribución Poisson, Sesgada, Uniforme, Bimodal y Normal](raincloud_plot.png)
*Figura 1: Raincloud Plot generado en este proyecto, superando las limitaciones del boxplot tradicional.*