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





