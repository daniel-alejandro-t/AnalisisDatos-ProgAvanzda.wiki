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

### Esquema para tratar los datos 
```scala
val dataSchema = StructType(
    Array(
        StructField("id_persona", DecimalType(26, 0), true), 
        StructField("anio", IntegerType, true), 
        StructField("mes", IntegerType, true), 
        StructField("provincia", IntegerType, true), 
        StructField("canton", IntegerType, true), 
        StructField("area", StringType, true), 
        StructField("genero", StringType, true), 
        StructField("edad", IntegerType, true), 
        StructField("estado_civil", StringType, true), 
        StructField("nivel_de_instruccion", StringType, true), 
        StructField("etnia", StringType, true), 
        StructField("ingreso_laboral", IntegerType, true), 
        StructField("condicion_actividad", StringType, true), 
        StructField("sectorizacion", StringType, true), 
        StructField("grupo_ocupacion", StringType, true), 
        StructField("rama_actividad", StringType, true), 
        StructField("factor_expansion", DoubleType, true)
    ))
  ``` 
### Lectura  de Archivo csv

```scala
val df = spark.read.option("myDataSchema","true").option("header","true").option("delimiter","\t").csv("/home/david/Datos_ENEMDU_PEA_v2.csv")
``` 
Eliminación de columnas innecesarias

```scala
val data2 = df.drop("id_persona")
``` 
Cambio de nombre por id de la provincia, aquì utilizamos `otherwise(when($"provincia" ===  2 , lit("Bovilar"))` de manera recursiva para cambiar el id de la provicia por su nombre

```scala
val data3=data2.withColumn("provincia", when($"provincia" ===  1 , lit("Azuay"))
                .otherwise(when($"provincia" ===  2 , lit("Bovilar"))
                        .otherwise(when($"provincia" === 3, lit("Caniar"))
                        .otherwise(when($"provincia" === 4, lit("Carchi"))
                        .otherwise(when($"provincia" === 5, lit("Cotopaxi"))
                        .otherwise(when($"provincia" === 6, lit("Chimborazo"))
                        .otherwise(when($"provincia" === 7, lit("El Oro"))
                        .otherwise(when($"provincia" === 8, lit("Esmeraldas"))
                        .otherwise(when($"provincia" === 9, lit("Guayas"))
                        .otherwise(when($"provincia" === 10, lit("Imbabura"))
                        .otherwise(when($"provincia" === 11, lit("Loja"))
                        .otherwise(when($"provincia" === 12, lit("Los Rios"))
                        .otherwise(when($"provincia" === 13, lit("Manabi"))
                        .otherwise(when($"provincia" === 14, lit("Morona Santiago"))
                        .otherwise(when($"provincia" === 15, lit("Napo"))
                        .otherwise(when($"provincia" === 16, lit("Pastaza"))
                        .otherwise(when($"provincia" === 17, lit("Pichincha"))
                        .otherwise(when($"provincia" === 18, lit("Tungurahua"))
                        .otherwise(when($"provincia" === 19, lit("Zamora Chinchipe"))
                        .otherwise(when($"provincia" === 20, lit("Galapagos"))
                        .otherwise(when($"provincia" === 21, lit("Sucumbios"))
                        .otherwise(when($"provincia" === 22, lit("Orellana"))
                        .otherwise(when($"provincia" === 23, lit("Santo Domingo de los Tsachilas"))
                        .otherwise(when($"provincia" === 24, lit("Santa  Elena"))
)   ))  )))))))))))))))))))))
```
## Anàlisis respecto de una variable
####¿Porcentaje de personas encuentadas por provincia ordenanda de forma decendente?

Para responder está pregunta presentamos la siguiente porción de código, donde seleccionamos la  variable provincia y hacemos los calculos nesecarios, y para esto usamos operaciones como: 

 1. **schema.last.name** está función nos permite recuperar la ultima columna del _dataframe_ que estamos generando  con el nombre `met1`,
pero por que utilizo esto, simplemente por que cuando se  realiza `count.cast("Double")/total *100`  ese es el nuevo nombre que toma la columna y cuando utilizamos funciones los valores cambian dependiendo de que variable se selecciona, pero esto lo veremos más a adelante

 2. **format_number('Porcentaje, 2)** está funcion que recibe dos párametros nos permite dar formato a la columna; es decir, el número de decimales que queremos ver pero no solo verlos ya que si deseamos uardar está información se conservara este formato, adicionalmente vemos `'Porcentaje`, el apostrofe es un azucar sintáctico para selecionar columnas asì como **$** o como **col("Porcentaje")**

```scala
val met1 = pro.select("provincia").groupBy("provincia").count().orderBy(desc("count"))
val total = pro.count
val met2 = met1.select($"provincia",'count.cast("Double")/total *100)
met2.withColumnRenamed(met2.schema.last.name,"Porcentaje").withColumn("Porcentaje", format_number('Porcentaje, 2)).show(24)
```
Así podemos responder con una tabla donde presentamos los porcentajes de personas ecuestadas por provincia, siengo la provincia de Guayas  con el mayor porcentaje.

| provincia | Porcentaje |
| --- | ---|
|Guayas                        |12.01     |
|Pichincha                     |9.50      |
|Tungurahua                    |8.09      |
|Azuay                         |7.14      |
|El Oro                        |6.44      |
|Manabi                        |5.48      |
|Cotopaxi                      |5.00      |
|Imbabura                      |4.54      |
|Los Rios                      |4.31      |
|Esmeraldas                    |3.69      |
|Chimborazo                    |3.46      |
|Loja                          |3.05      |
|Napo                          |2.69      |
|Orellana                      |2.60      |
|Caniar                        |2.47      |
|Santa  Elena                  |2.43      |
|Carchi                        |2.43      |
|Santo Domingo de los Tsachilas|2.40      |
|Bovilar                       |2.37      |
|Morona Santiago               |2.35      |
|Zamora Chinchipe              |2.31      |
|Pastaza                       |2.31      |
|Sucumbios                     |2.26      |
|Galapagos                     |0.68      |


### 2. ¿ Cuál es el procentaje de hombres y mujeres por año de la Provincia de Loja ?
Con el fin de escoger cualquier provincia y cualquier año creamis la funcion provincia que recibe dos parametros, el nombre de la provincia y el año y devuelve una tabla con el porcentaje hombres y mujeres respecto del año. 

```scala
def provincia(provincia:String, anio:Int)={
    val met1 = pro.select("provincia","anio","genero").filter($"provincia"  === provincia && $"anio" ===anio).groupBy("provincia","genero").count()//.show
    val total = pro.filter($"provincia" === provincia && $"anio" ===anio).count()
    
    val hombres  = met1.filter('genero === "1 - Hombre")
    val mujeres =  met1.filter('genero === "2 - Mujer")
    
    val h = hombres.select($"provincia",'count.cast("Double")/total *100)
    val m  =mujeres.select($"provincia",'count.cast("Double")/total *100)  
    
    val h1 =  h.withColumnRenamed(h.schema.last.name,"Hombres").withColumn("Hombres", format_number('Hombres, 2))
    val m1 =  m.withColumnRenamed(m.schema.last.name,"Mujeres").withColumn("Mujeres", format_number('Mujeres, 2))
    
    val result = h1.join( m1 ,Seq("provincia") )//.withColumn("porcentaje", format_number($"porcentaje", 3)
    
    result.show
    
    println(" Análisis del  % género en el año : "+anio+", y provincia de: "+ provincia.toUpperCase)
}
``` 
Lo especial de esta funcion es que generamos dos **dataframes** h1 y m2 que repredentan hombres y mujeres y luego los unimos mediante la función ***join** obteniendo un solo **dataframe**, entonces lo que hace esta función recibe 2 parametros los cuales sin el dataframe a combinar y la Secuencia con el nombre de la columna que sirve para poder unir en base a una referemcia de conparacion asi de esta manera no es nesecario comparar las columanas provincia de cada dataframe y con esto se evita la redunfancia de columnas con nombre de provincia 


provincia("Loja",2015)       
 
|provincia|Hombres|Mujeres|
| --- | --- | --- |
|     Loja|  56.78|  43.22|

~~~
 Análisis del  % género en el año : 2015, y provincia de: LOJA
~~~

provincia("Loja",2016)

|provincia|Hombres|Mujeres|
| --- | --- | --- |
|     Loja|  55.16|  44.84|

~~~
 Análisis del  % género en el año : 2016, y provincia de: LOJA
~~~

|provincia|Hombres|Mujeres|
| --- | --- | --- |
|     Loja|  55.53|  44.47|

~~~
 Análisis del  % género en el año : 2017, y provincia de: LOJA
~~~

provincia("Pichincha",2018)

|provincia|Hombres|Mujeres|
| --- | --- | --- |
|Pichincha|  55.90|  44.10|

~~~
 Análisis del  % género en el año : 2018, y provincia de: PICHINCHA
~~~

### 3. ¿ promedio de las edades en la provincia de Loja?

Para responder de manera adecuada esta pregunta primero redondeamos el promedio de edades y luego convertimos a entero, y asi responde que la edad  promedio en Loja es: 43 años
``` scala
pro.filter($"provincia" === "Loja").agg(max("edad"), min("edad"), round(avg("edad"))as("edad Promedio")).select($"max(edad)",$"min(edad)",$"edad Promedio".cast("Integer")).show
```
_Solución expresada en una tabla_

|max(edad)|min(edad)|edad Promedio|
| --- | --- | ----|
|98|15|43|


### 4. ¿ promedio del factor de expansión en la provincia de Loja?

El factor de expansión se interpreta como la cantidad de personas en la población, que representa una persona en la muestra.

Solución:
```scala
pro.filter($"provincia" === "Loja").agg(max("factor_expansion"), min("factor_expansion"), avg("factor_expansion"))
.withColumn("max(factor_expansion)",format_number($"max(factor_expansion)", 2))
.withColumn("min(factor_expansion)",format_number($"min(factor_expansion)", 2))
.withColumn("avg(factor_expansion)",format_number($"avg(factor_expansion)", 2))
.show

```


|max(factor_expansion)|min(factor_expansion)|avg(factor_expansion)|
| ---- | --- | --- |
|     99.95|   100.01|               249.03|

###  5. ¿Cuántos cantones tiene cada provincia?
Para responder a está pregunta nos ayudamos en una pequeña función la cual imprime el número de cantones por provincia

```scala 
def numCantones(canton: String){
println("el número de cantonces de la provincia de: " +canton+ " ,son: " +pro.select("provincia","canton").groupBy($"provincia",$"canton").count.filter('provincia  === canton).distinct().count() )
}

val cantones = pro.select("provincia").distinct().collectAsList
var i= 0
while(i < 24 ){
    numCantones(cantones.get(i).toString.substring(1,cantones.get(i).toString.length-1))
    i= i+1;
}
```
~~~
el número de cantonces de la provincia de: Manabi ,son: 22
el número de cantonces de la provincia de: Cotopaxi ,son: 7
el número de cantonces de la provincia de: Santa  Elena ,son: 3
el número de cantonces de la provincia de: Pichincha ,son: 8
el número de cantonces de la provincia de: Bovilar ,son: 7
~~~

Código: Notebook Una variable

### Análisis Ingreso Laboral

Este fue unos  de los primeros análisis que generamos aunque no es del todo correcto, nos permitimos dejarlo ya que nos sirve como gateway hacia los **OutLiers**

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

### OutLiers



# Anàlisis Multivariado
### Funciónes 
```scala
def nivelInstruccion2(nInstrc:String, anio:Int)={
    
    val aux = pro.select("nivel_de_instruccion","ingreso_laboral","anio","genero").filter($"nivel_de_instruccion"  === nInstrc && $"anio" ===anio).groupBy("nivel_de_instruccion","genero")
        .agg(count('nivel_de_instruccion).as("count"), avg('ingreso_laboral),  max('ingreso_laboral))
        
    val total = pro.filter($"nivel_de_instruccion" === nInstrc && $"anio" ===anio).count()
    
    val hom = aux.filter('genero === "1 - Hombre").drop('genero).select($"nivel_de_instruccion",$"avg(ingreso_laboral)",$"max(ingreso_laboral)",$"count".cast("Double")/total *100)
    val hom2 = hom.withColumnRenamed(hom.schema.last.name,"Hombres").withColumn("Hombres", format_number('Hombres, 2) ).withColumnRenamed("avg(ingreso_laboral)","SueldoPromedioHombres")
                .withColumn("SueldoPromedioHombres", format_number('SueldoPromedioHombres, 2) )
                .withColumnRenamed("max(ingreso_laboral)","SueldoMaxHombres")
    
    val muj = aux.filter('genero =!= "1 - Hombre").drop('genero).select($"nivel_de_instruccion",$"avg(ingreso_laboral)",$"max(ingreso_laboral)",$"count".cast("Double")/total *100)
    val muj2 = muj.withColumnRenamed(muj.schema.last.name,"Mujeres").withColumn("Mujeres", format_number('Mujeres, 2) ).withColumnRenamed("avg(ingreso_laboral)","SueldoPromedioMujeres")
                .withColumn("SueldoPromedioMujeres", format_number('SueldoPromedioMujeres, 2) )
                .withColumnRenamed("max(ingreso_laboral)","SueldoMaxMujeres")
    
    hom2.join( muj2 , "nivel_de_instruccion").select($"nivel_de_instruccion",$"Hombres" ,$"Mujeres" ,$"SueldoPromedioHombres" ,$"SueldoPromedioMujeres" ,$"SueldoMaxHombres" ,$"SueldoMaxMujeres").show     
}  
```
Resultado de la funcion denomina nivelInstruccion2
```scala
nivelInstruccion2("10 - Post-grado",2019)
```
nivel_de_instruccion | Hombres | Mujeres | SueldoPromedioHombres | SueldoPromedioMujeres | SueldoMaxHombres | SueldoMaxMujeres 
--| --| --| --| --| --| --  
10 - Post-grado | 48.82 | 51.18 | 1,805.20 | 1,485.12 | 20000 | 25300 

### KNN k- Nearest Neighbor
Importación de librerías necesarias para hacer uso del modelo declasificación knn
```scala
import org.apache.spark._
import org.apache.spark.sql.SQLContext
import org.apache.spark.sql.types._
import org.apache.spark.sql.functions._
import org.apache.spark.sql._
import org.apache.spark.ml.feature.VectorAssembler
import org.apache.spark.ml.clustering.KMeans
import org.apache.spark.mllib.linalg.Vectors
```
Para trabajar con el data frame no se necetia el *header*, ya que genera error cuando lo mantenemos, así que debemos eliminarlo
```scala
val header = df.first()
val dfh = df.filter(_!=header)
val nuevoDF=  dfh.filter('anio === 2019).select($"id_Persona",$"edad",$"ingreso_laboral")
val finalDF = nuevoDF.filter("ingreso_laboral is not null").filter( $"edad" >18 )
```
Además filtramos los nulos, las personas mayores a 18 años y solo queremos una porción del volumen de datos asi  que tambien filtramos por el año 2019

Ahora empezamos realmente a trabajar los datos ya que construimos un **Array** con las caracteristicas para calcular la distancia euclidiana, y nombramos a esa variable *featureCols*, luego  creamos una estructura **VectorAssembler** y seteamos las columnas, con el fin de tranformar el data frame en la estructura para  realizar la clasificación 
```scala
val featureCols = Array("edad","ingreso_laboral")
val assembler = new VectorAssembler().setInputCols(featureCols).setOutputCol("features")
val df2 = assembler.transform(finalDF)
```

```scala
val Array(trainingData, testData) = df2.randomSplit(Array(0.3,0.6))
```
```scala
val kmeans = new KMeans().setK(6).setFeaturesCol("features").setPredictionCol("prediction")
val model = kmeans.fit(df2)
val categories = model.transform(testData)
```

![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/KNN.png)





