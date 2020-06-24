# ANÁLISIS EXPLORATORIO DE DATOS

El análisis exploratorio de datos (Exploratory Data Analysis, EDA) o estadística descriptiva es un paso previo e imprescindible a la hora de comprender los datos con los que se va a trabajar y altamente recomendable para una correcta metodología de investigación.

El objetivo de este análisis es explorar, describir, resumir y visualizar la naturaleza de los datos recogidos en las variables aleatorias del proyecto o investigación de interés, mediante la aplicación de técnicas simples de resumen de datos y métodos gráficos sin asumir asunciones para su interpretación.

La presentación de resultados de forma concisa y clara de un conjunto de datos, es el anális  que vamos a realizar en nuestro proyecto, por ejemplo obtener un resultado de cual grupo ocupacional tiene el mayor ingreso laboral.
![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/edad.png)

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
data.withColumn("range", when($"ingreso_laboral" >  0 and $"ingreso_laboral" <= 400, lit("1-400 Ingreso menor al salario básico"))
                .otherwise(when($"ingreso_laboral" > 400 and $"ingreso_laboral" <= 1000, lit("Ingreso entre  $400 y $1000"))
                        .otherwise(when($"ingreso_laboral" > 1000 and $"ingreso_laboral" <= 2000, lit("Ingreso mayor a $2000"))
                )   ) ).groupBy("range").count().orderBy("range").show(false)

```
Y mostramos nuestro rsultado en la siguiente tabla

Range| Count 
 --| --
 null                                 | 142601
 1-400 Ingreso menor al salario básico| 272958
 Ingreso entre  $400 y $1000          | 169601
 Ingreso mayor a $2000                | 37616
