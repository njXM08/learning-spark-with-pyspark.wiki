# Welcome to the learning-spark-with-pyspark wiki!

### Datetime parsing issue due to version upgrade to Spark 3.0
* Exception raised: 

`org.apache.spark.SparkUpgradeException: You may get a different result due to 
the upgrading of Spark 3.0: Fail to parse '12/1/2010 8:26' in the new parse`

* Solution: 

https://stackoverflow.com/questions/62602720/string-to-date-migration-from-spark-2-0-to-3-0-gives-fail-to-recognize-eee-mmm

` park = SparkSession.builder.appName("app").getOrCreate()`

`spark.conf.set("spark.sql.legacy.timeParserPolicy","LEGACY")`