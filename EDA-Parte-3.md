# JOIN
En nuestro proyecto en la funciones ya hemos utilizado algunas veces join para unir dataframes pero  en el siguiente cargamos un csv extra para los cantones

Integración de las columnas nombreCanton y nombreProvincia, gracias al uso de la operación join y pasado como segundo parametro una Secuencia de provincia y canton,así evitamos redundancia de dos columnas con el nombre provincia

```scala
val cantones = codigos.select('canton,'nombreCanton)
val provincias = codigos.select('provincia,'nombreProvincia)
val nuevoDF=df.join(codigos,Seq("canton","provincia"))
``` 
Resultado Join:
![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/cantonesss.png)

# KNN k- Nearest Neighbor


K-means es un algoritmo de clasificación no supervisada (clusterización) que agrupa objetos en k grupos basándose en sus características. El agrupamiento se realiza minimizando la suma de distancias entre cada objeto y el centroide de su grupo o cluster. Se suele usar la distancia cuadrática.

El algoritmo consta de tres pasos:

1. Inicialización: una vez escogido el número de grupos, k, se establecen k centroides en el espacio de los datos, por ejemplo, escogiéndolos aleatoriamente.
2. Asignación objetos a los centroides: cada objeto de los datos es asignado a su centroide más cercano.
3. Actualización centroides: se actualiza la posición del centroide de cada grupo tomando como nuevo centroide la posición del promedio de los objetos pertenecientes a dicho grupo.("kmeans", 2020)


Ejemplo en el que me base ("Aplicando KMeans en el análisis de datos - KMeans con Zeppelin y Spark - zylk", 2020)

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


"**`VectorAssembler`** es un transformador que combina una lista dada de columnas en una sola columna vectorial. Es útil para combinar características sin procesar y características generadas por diferentes transformadores de características en un solo vector de características, con el fin de entrenar modelos ML como la regresión logística y los árboles de decisión. VectorAssembler acepta los siguientes tipos de columnas de entrada: todos los tipos numéricos, tipo booleano y tipo vectorial. En cada fila, los valores de las columnas de entrada se concatenarán en un vector en el orden especificado."("Extracting, transforming and selecting features - spark.ml - Spark 1.6.1 Documentation", 2020)

Para KMeans las features tienen que ser numéricas (ya que opera con el concepto de distancia, la agrupación la hace en base a la proximidad de los puntos)

```scala
val featureCols = Array("edad","ingreso_laboral")
val assembler = new VectorAssembler().setInputCols(featureCols).setOutputCol("features")
val df2 = assembler.transform(finalDF)
```
Indicamos que % de los datos se van a usar para entrenar y que % se va a usar par hacer el test en este caso 30/60
```scala
val Array(trainingData, testData) = df2.randomSplit(Array(0.3,0.6))
```
```scala
val kmeans = new KMeans().setK(6).setFeaturesCol("features").setPredictionCol("prediction")
val model = kmeans.fit(df2)
val categories = model.transform(testData)
```

![](https://github.com/daniel-alejandro-t/AnalisisDatos-ProgAvanzda/blob/master/wiki/imagenes/KNN.png)





