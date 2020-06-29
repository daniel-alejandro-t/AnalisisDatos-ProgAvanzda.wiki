# ANÁLISIS EXPLORATORIO DE DATOS

El análisis exploratorio de datos (Exploratory Data Analysis, EDA) o estadística descriptiva es un paso previo e imprescindible a la hora de comprender los datos con los que se va a trabajar y altamente recomendable para una correcta metodología de investigación.

El objetivo de este análisis es explorar, describir, resumir y visualizar la naturaleza de los datos recogidos en las variables aleatorias del proyecto o investigación de interés, mediante la aplicación de técnicas simples de resumen de datos y métodos gráficos sin asumir asunciones para su interpretación.

### Descripciòn de todos los datos numéricos: anio, mes, provincia, canton, edad e ingreso_laboral. 
* Anio  es el año calendario en el que se realizo la Encuesta Nacional de Empleo y Desempleo ( ENENMDU )
* mes._  dato cuantitativo representativo, se lo toma en cuartiles; es decir que solo encontraremos datos como: 3, 6, 9 y 12 que representan los meses de marzo, junio, septiembre y diciembre.
* Provincia._   dato numérico que representa el id de cada una de las  24 provincias del Ecuador
* Cantón._ data de 4 dígitos donde los dos primeros números corresponden a la provincia y los dos siguientes al cantón
* Edad._ especifica el tiempo de vida del encuestado
* Ingreso laboral._ dato del tipo decimal, como su nombre lo dice es el dinero que tiene a cambio de su trabajo

### Análisis Ingreso Laboral
Para  este análisis podemos darnos cuenta que no podemos usar el método  **.groupBy**, porque  las personas ingresan diferten datos  en su ingreso laboral,al realizar la operación constatamos lo antes mecionado, y obtemos el siguiente resultado:
```scala 
data.select("ingreso_laboral").distinct().count()
```
~~~
res0: Long = 3986
~~~

Entonces lo que hacemos es agruparpor rangos:

```scala 
val AIL = data2.withColumn("range", when($"ingreso_laboral" >  0 and $"ingreso_laboral" <= 400, lit("1-400 Ingreso menor al salario básico"))
                .otherwise(when($"ingreso_laboral" > 400 and $"ingreso_laboral" <= 1000, lit("Ingreso entre  $400 y $1000"))
                .otherwise(when($"ingreso_laboral" > 1000 and $"ingreso_laboral" <= 2000, lit("Ingreso mayor a $2000"))
                )  ) ).groupBy("range").count().orderBy("range")
val  registros =data2.count.toDouble  
val tableAIL = AIL.select($"range",$"count"/registros*100).withColumnRenamed( "((count / 622776.0) * 100)","porcentaje")
tableAIL.show(false)
tableAIL.createOrReplaceTempView("AIL")

```
Y mostramos nuestro rsultado en la siguiente tabla

Range| Porcentaje 
 --| --
 null                                 | 22.9
 1-400 Ingreso menor al salario básico| 43.82
 Ingreso entre  $400 y $1000          | 27.23
 Ingreso mayor a $2000                | 6.04

### Resultados por Zeppelin
![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/procentaje.png)