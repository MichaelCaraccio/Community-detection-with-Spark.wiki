# Journal de travail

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