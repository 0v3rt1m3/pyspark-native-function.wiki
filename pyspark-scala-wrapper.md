Scala define udf

`object UDFs {`

  `import org.apache.spark.sql.expressions.UserDefinedFunction`
  `import org.apache.spark.sql.functions.udf`

  `def geohash(lat: Double, lon:Double): String = GeoHash.encodeHash(lat,lon)`
  `def udfGeohash = udf(geohash _)`

  `def times1000(field: Double): Double = field * 1000`
  `def udfTimes1000 = udf(times1000 _)`
`}`

Pyspark create scala wrapper

`from pyspark.sql.column import Column`
`from pyspark.sql.column import _to_java_column`
`from pyspark.sql.column import _to_seq`
`from pyspark.sql.functions import col`

`def udfGeohashScalaWrapper(lat, lon):`
    `_geohash = sc._jvm.sparkudfperformance.UDFs.udfGeohash()`
    `return Column(_geohash.apply(_to_seq(sc, [lat, lon], _to_java_column)))`

`def udfTimes1000ScalaWrapper(field):`
    `_times1000 = sc._jvm.sparkudfperformance.UDFs.udfTimes1000()`
    `return Column(_times1000.apply(_to_seq(sc, [field], _to_java_column)))`