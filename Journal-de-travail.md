# Journal de travail

## 09.03.2015

- Demande d’installation de Scala et SBT sur le cluster.
- Lecture d’un tutoriel sur Scala : 
+ http://scala-lang.org/documentation/getting-started.html?\_ga=1.175328293.666713594.1425888074#your\_first\_lines\_of\_code

Comment soumettre une application à Spark :
+ https://spark.apache.org/docs/latest/submitting-applications.html

Je pense donc soumettre deux applications, l’une pour le live streaming :
**La première en Scala**
Cette première application devra tirer les informations de Twitter et les stocker sur cassandra.

**La seconde en Python**
Celle-ci sera utilisé pour le traitement des données. Elle se connectera à Cassandra.

### Spark Cassandra Connector
Ajouter à SBT : 
```Scala
libraryDependencies += "com.datastax.spark" %% "spark-cassandra-connector" % "1.2.0-alpha3"
```
+ http://www.scala-sbt.org/0.12.2/docs/Getting-Started/Hello.html


### Installation de SBT et Scala sur Mac OX
Liens :
 - SBT : [http://www.scala-sbt.org/0.13/tutorial/Installing-sbt-on-Mac.html]
```
port install sbt
```

### Test sbt - Hello world
```
$ mkdir hello
$ cd hello
$ echo 'object Hi { def main(args: Array[String]) = println("Hi!") }' > hw.scala
$ sbt
> run
```
**Résultat => OK**

### Construction du projet
Création de l’arborescence
+http://www.scala-sbt.org/0.12.2/docs/Getting-Started/Hello.html

Ajout de la ligne suivante :
```
libraryDependencies += "org.apache.spark" % "spark-streaming-twitter_2.10" % "1.2.1"
```

La liste des artifacts se trouvent sur:
+ http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22org.apache.spark%22%20AND%20v%3A%221.2.1%22

Les fichiers jars doivent être dans le dossier : lib

Quelques erreurs utiles trouvés sur Stackoverflow:
+ http://stackoverflow.com/questions/24303314/spark-scala-init-error-on-build


## 08.03.2015
Lecture de l’api stream pour Scala.
Apprentissage de quelques notions de Scala.
Je vais me baser sur ce code exemple : [TwitterPopularTags Scala Example](https://github.com/apache/spark/blob/master/examples/src/main/scala/org/apache/spark/examples/streaming/TwitterPopularTags.scala)

Je me rends compte que Scala n’est pas installé sur le cluster...
J’ai envoyé un email à Geister pour savoir ce qu’il en est.

Connexion à Spark exemple :
+ http://planetcassandra.org/getting-started-with-apache-spark-and-cassandra/
+ https://github.com/datastax/spark-cassandra-connector

## 03.03.2015
Après discussion avec M.Ghorbel, nous n’allons pas nous intéresser à Flume mais plutôt aux outils Spark en Scala.

## 02.03.2015
* Installation de Cloudera [Site Officiel](http://www.cloudera.com/content/cloudera/en/documentation/core/latest/topics/cloudera_quickstart_vm.html)
* Visionnage de https://www.youtube.com/watch?v=xc7Lc8RA8wE
* Téléchargement de Spark version pre-build for Hadoop 2.4 et upload sur le cluster
* Test avec Spark Streaming avec cet exemple (word count): [Exemple](https://spark.apache.org/docs/latest/streaming-programming-guide.html)

En lançant dans un terminal le programme
```
../spark-1.2.1-bin-hadoop2.4/bin/spark-submit ./network_wordcount.py localhost 9998
```

**network_wordcount.py**

```python
import sys

from pyspark import SparkContext
from pyspark.streaming import StreamingContext

if __name__ == "__main__":
    if len(sys.argv) != 3:
        print >> sys.stderr, "Usage: network_wordcount.py <hostname> <port>"
        exit(-1)
    sc = SparkContext(appName="PythonStreamingNetworkWordCount")
    ssc = StreamingContext(sc, 1)

    lines = ssc.socketTextStream(sys.argv[1], int(sys.argv[2]))
    counts = lines.flatMap(lambda line: line.split(" "))\
                  .map(lambda word: (word, 1))\
                  .reduceByKey(lambda a, b: a+b)
    counts.pprint()

    ssc.start()
    ssc.awaitTermination()
```
Et lancer dans un autre terminal le netcat qui écoute sur le port 9998
```
nc -lk 9998
```
## 01.03.2015

* Connexion au cluster
* Téléchargement de spark
* Lecture du quick guide : https://spark.apache.org/docs/latest/quick-start.html

## 25.02.2015
* Premier essaie avec l'API Streaming de Twitter
* J'ai préféré l'utilisation de Tweepy par rapport aux autres API
* Exemple d'essaie Twitter : [Tweepy example](https://github.com/MichaelCaraccio/Tweepy-examples/blob/master/visualisationTweetAssociation.py)

## 23.02.2015
* Lecture des diapositives sur Cassandra
* Aide reçu par M.Droz concernant Spark
* Accès SSH pour le cluster reçu
* 

## 17.02.2015
* Renseignement sur Hadoop, Cassandra
* Lecture de documents et rechercher sur internet

## 16.02.2015
Lecture de différents documents : 
* Anciens travail de Bachelor en relation avec le projet actuel
* Premier entretien