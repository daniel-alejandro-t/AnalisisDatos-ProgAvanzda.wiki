# OutLiers
**¿ Qué son outliers?**

Los valores atípicos (outilers en inglés) son aquellos puntos que están mas allá del límite inferior o superior.

"Puedes ver como crear gráficos de tipo BoxPlot con Atlas SBI en nuestro artículo del KBase Representación de cuartiles con BoxPlot, en este artículo explicamos los pasos necesarios tanto para calcular los cuartiles con instrucciones SQL, como los pasos necesarios para construir el gráfico". (Montes, 2020)


Definiciones Previas

Primer cuartil: el 25% de los valores son menores o igual a este valor (punto 2 en el gráfico anterior).
Mediana o Segundo Cuartil: Divide en dos partes iguales la distribución. De forma que  el 50% de los valores son menores o igual a este valor (punto 3 en el gráfico siguiente).
Tercer cuartil: el 75% de los valores son menores o igual a este valor (punto 4 en el gráfico siguiente).
Rango Intercuartílico (RIC): Diferencia entre el valor del tercer cuartil y el primer cuartil.

Proceso
1. Para no abrazar errores, lo primero que debemos hacer y filtrar los datos nulos
2. Calcular los cuartiles con  **`stat.approxQuantile`** 
3. Calcular la desviación estándar y el promedio con: **`stddev`** y **`mean`** 
4. Calcular limite superior e inferior
5. Calculo de IQR; es decir el rango intercuartil
6. Presentar los datos considerados como valores admisibles


```scala
val data2= df.drop("id_persona").select($"ingreso_laboral").filter("ingreso_laboral is NOT  NULL")
data2.summary().show
val inilimit =0
val finlimit = 146030
val outliers = data2.stat.approxQuantile("ingreso_laboral",Array(0.25,0.75),0.00)
val dest= data2.select(stddev("ingreso_laboral")).first()(0).asInstanceOf[Double]
val avg= data2.select(mean("ingreso_laboral")).first()(0).asInstanceOf[Double]
val li = dest - 3 * avg
val ls = dest + 3 * avg
```
~~~
val newslimits = data2.filter(expr("ingreso_laboral") <= ls)
newslimits.toDF.summary().show
~~~

|summary|  ingreso_laboral|
| --- | --- |
|  count|           497044|
|   mean|435.3529385728426|
| stddev|378.2715590246983|
|    min|                0|
|    25%|              165|
|    50%|              360|
|    75%|              564|
|    max|             2229|

De la misma manera calculamos los valores átipicos de la variable **factor_expansión**, y lo podemos encontrar en el notebook Outliers Fato de Expansión

# Análisis Multivariado

Con el fin de  poder  tener datos especificos sin reescribir código creamos algunas funciones, como por ejemplo **`nivelInstruccion2`**, la que recibe dos parametros el nivel de instrucción y el año.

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
Resultado:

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





