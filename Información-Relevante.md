# ¿QUE ES BIGDATA?

Con una simple traducciòn podemos darnos cuenta que se trata de grandes datos.
 
Pero no es la cantidad de datos lo que es importante. Lo que importa con el Big Data es lo que las organizaciones hacen con los datos. Big Data se puede analizar para obtener ideas que conduzcan a mejores decisiones y movimientos de negocios estratégicos.

![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/BIGDATA.png)

Aunque el tamaño utilizado para determinar si un conjunto de datos determinado se considera Big Data no está firmemente definido y sigue cambiando con el tiempo, la mayoría de los analistas y profesionales actualmente se refieren a conjuntos de datos que van desde 30-50 Terabytes a varios Petabytes.

**Nuestro proyecto no se considera como BIGDATA por ovias razones, pero nos sirve como introducción para  tener una noción de como trabajar con un volumen de datos.**

## ¿Por qué el Big Data es tan importante?

"Lo que hace que Big Data sea tan útil para muchas empresas es el hecho de que proporciona respuestas a muchas preguntas que las empresas ni siquiera sabían que tenían. En otras palabras, proporciona un punto de referencia. Con una cantidad tan grande de información, los datos pueden ser moldeados o probados de cualquier manera que la empresa considere adecuada. Al hacerlo, las organizaciones son capaces de identificar los problemas de una forma más comprensible."(PowerData, 2020)

La recopilación de grandes cantidades de datos y la búsqueda de tendencias dentro de los datos permiten que las empresas se muevan mucho más rápidamente, sin problemas y de manera eficiente. También les permite eliminar las áreas problemáticas antes de que los problemas acaben con sus beneficios o su reputación.

El análisis de Big Data ayuda a las organizaciones a aprovechar sus datos y utilizarlos para identificar nuevas oportunidades. Eso, a su vez, conduce a movimientos de negocios más inteligentes, operaciones más eficientes, mayores ganancias y clientes más felices. Las empresas con más éxito con Big Data consiguen valor de las siguientes formas:

* **Reducción de coste** Las grandes tecnologías de datos, como Hadoop y el análisis basado en la nube, aportan importantes ventajas en términos de costes cuando se trata de almacenar grandes cantidades de datos, además de identificar maneras más eficientes de hacer negocios.
* **Más rápido**, mejor toma de decisiones. Con la velocidad de Hadoop y la analítica en memoria, combinada con la capacidad de analizar nuevas fuentes de datos, las empresas pueden analizar la información inmediatamente y tomar decisiones basadas en lo que han aprendido.
* **Nuevos productos y servicios**. Con la capacidad de medir las necesidades de los clientes y la satisfacción a través de análisis viene el poder de dar a los clientes lo que quieren. Con la analítica de Big Data, más empresas están creando nuevos productos para satisfacer las necesidades de los clientes.


## ¿QUE ES  APACHE SPARK?

"Apache Spark es hoy en día una de las tecnologías más influyente y de importancia en el mundo del Big Data. Es un sistema computacional de clústeres abiertos, motor de análisis unificado, ultrarrápido para Big Data y Machine Learning."(Spark?, 2020)

![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/AS.png)

Desde su lanzamiento, Apache Spark , ha sido rápidamente adoptado por empresas en una amplia gama de industrias. Se ha convertido rápidamente en la mayor comunidad de código abierto en big data, con más de 1000 colaboradores de más de 250 organizaciones tecnológicas, lo que hace la programación más accesible para los científicos de datos.
Beneficios de Apache Spark

**Velocidad**

Spark puede ser 100 veces más rápido que Hadoop para el procesamiento de datos a gran escala al explotar la computación en memoria y otras optimizaciones. También es rápido cuando los datos se almacenan en el disco, y actualmente tiene el récord mundial para la clasificación en disco a gran escala.

**Facilidad de uso**

Spark tiene API fáciles de usar para operar en grandes conjuntos de datos. Esto incluye una colección de más de 100 operadores para transformar datos y APIs de marcos de datos familiares para manipular datos semiestructurados. APIs como Java, Scala, Phyton y R. También es conocido por su facilidad de uso a la hora de crear algoritmos que adquieren todo el conocimiento de datos muy complejos.

**Un motor unificado**

Spark viene empaquetado con bibliotecas de nivel superior, que incluyen soporte para consultas SQL, transmisión de datos, aprendizaje automático y procesamiento de gráficos. Estas bibliotecas estándar aumentan la productividad del desarrollador y se pueden combinar sin problemas para crear flujos de trabajo complejos.

Apache Spark se compone de :

1. **Spark SQL**: Módulo de procesamiento de datos estructurados y semi-estructurados. Con esto se podrá transformar y realizar operaciones sobre los RDD o los dataframes. Especial para el tratamiento de los datos.
2. **Spark Core**: Núcleo del framework. Es la base de librerías donde se apoya el resto de los módulos.
3. **Spark MLLib**: Es una librería muy completa que contiene numerosos algoritmos de Machine Learning, tanto de clusterización, clasificación, regresión, etc. Nos permite, de una forma amigable, poder utilizar algoritmos de Machine Learning.
4. **Spark Streaming**: Es el que permite la ingesta de datos en tiempo real. Si tenemos una fuente, por ejemplo Kafka o Twitter, con este módulo podemos ingestar los datos de esa fuente y volcarlos a un destino. Entre la ingesta de datos y su volcado posterior, podemos tener una serie de transformaciones.
5. Spark Graph: Permite el procesamiento de grafos (DAG). No permite pintar grafos, sino que permite crear operaciones con grafos, con sus nodos y aristas, e ir realizando operaciones.

## ¿Qué es Catalyst?

Spark SQL fue diseñado con un optimizador llamado Catalyst basado en la programación funcional de Scala. Sus dos propósitos principales son: primero, añadir nuevas técnicas de optimización para resolver algunos problemas con “big data” y segundo, permitir a los desarrolladores ampliar y personalizarnm las funciones del optimizador.

### Fases

Las cuatro fases de la transformación que realiza Catalyst son las siguientes:

**1. Análisis**

La primera fase de la optimización de Spark SQL es el análisis. Spark SQL se empieza con una relación a ser procesada que puede ser de dos formas.  Una forma seria desde un AST (abstract syntax tree) retornado por un parseador SQL, y por otra otra parte a partir de un objeto DataFrame de la API de Spark SQL.

**2. Plan lógico de optimización**

La segunda fase es el plan lógico de optimización. En esta fase se aplica la optimización basada en reglas al plan lógico. Es posible añadir nuevas reglas de forma sencilla.

**3. Plan físico**

En la fase del plan físico, Spark SQL toma el plan lógico y genera uno o más planes físicos usando los operadores físicos que coinciden con el motor de ejecución de Spark. El plan a ejecutarse se selecciona usando el modelo basado en costes (comparación entre costes de los modelos).

**4. Generación de código**

La generación de código es la fase final de la optimización de Spark SQL. Para ejecutar en cada máquina, es necesario la generación de código Java bytecode.

![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/Catalyst-flow.png)

Fuente: _Fases del plan de consultas en Spark SQL. Los cuadrados redondeados representan los Catalyst trees, https://blog.bi-geek.com/spark-sql-optimizador-catalyst/_


Nos permite ver su funcionamiento mediante código:
```scala 
df.explain(extended = true)
```
![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/explain.png)


***

Bibliografía :

1. Spark?, 0., 2020. Analytics10 | ¿Qué Es Apache Spark?. [online] Analytics10.com. Available at: <https://www.analytics10.com/que-es-apache-spark/> [Accessed 12 July 2020]. 

2. PowerData, G., 2020. Big Data: ¿En Qué Consiste? Su Importancia, Desafíos Y Gobernabilidad. [online] Powerdata.es. Available at: <https://www.powerdata.es/big-data> [Accessed 17 July 2020]. 

3. Catalyst, Riaza, 2020,Optimizador Catalyst de Spark SQL| ¿Que es Catalyst? [online] Bigeek.com Available at: <https://blog.bi-geek.com/spark-sql-optimizador-catalyst/> [Accessed 17 July 2020]. 