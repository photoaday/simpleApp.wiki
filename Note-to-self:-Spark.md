
### spark-submit

    $ spark-submit --master --class <class name> <name of jar>

#### Example: Running jar file locally
     $ spark-submit --master local[*] --class wordcount wordcount.jar

