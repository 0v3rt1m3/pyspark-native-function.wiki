Create Registration Class on scala
```
  spark.sessionState
      .functionRegistry
      .registerFunction(function._1, function._2, function._3)
```



Register function by executing:
`sc._jvm.com.spark.native.functions.Registration.registerFunctions(spark._jsparkSession)`