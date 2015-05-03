# Journal de travail

## 28.04.2015 -> 04.05.2015

Rédaction du rapport et clean des projets GitHub

## 27.04.2015

J'ai toutes les informations concernant l'émetteur et le destinataire des tweets. J'arrive a tout stocker dans la base de données. Juste un problème avec l'API REST de Twitter, elle a une limit de requetes (180 pour 15mn) donc je dépasse largement cette limite.

Après discussion avec M.Ghorbel, je stocke uniquement le user name du destinataire, sans essayer de saisir ses informations personnes (risque que le nom de l'utilisateur soit mal orthographier)

## 20.04.2015

Option supplémentaire demandé par M.Ghorbel, je dois récupérer les échanges entre personnes, stocker ces informations.

Penser à parser le tweet pour récupérer le nom de l'utilisateur.

## 13.04.2015

J'arrive à utiliser le SparkStreaming ainsi que la sauvegarde sur Cassandra.. C'était pas de la tarte.
Beaucoup de lecture cette semaine pour tenter de résoudre ce problème.

## 06.04.2015

La version 1.3.0 met en péril les applications deja programmée. En effet, le spark-cassandra-connector ne fonctionne plus. Je repasse à la version 1.2.0

Mise à jour de Twitter4J. Je modifie la base de données et agrandi le nombre de champs que je vais enregistrer dans la base de données.

## 30.03.2015

Création du premier Spark-Cassandra-Connector, j'ai créer la base de données de test et j'effectue des tests de lecture avec le SparkContext. Ca a l'air de fonctionner mais j'ai des problèmes avec le SparkStreaming.

## 23.03.2015
Maintenant que tout est installé, je vais tester mes anciennes applications.
Quelques modifications sont tout de même nécessaire:

```Bash
# built.sbt
libraryDependencies ++= Seq(
  "org.apache.spark" %% "spark-core"              % "1.3.0" % "provided",
  "org.apache.spark" %% "spark-streaming"         % "1.3.0" % "provided",
  "org.apache.spark" %% "spark-streaming-twitter" % "1.2.0")
```

```Bash
sbt clean
sbt compile
sbt assembly
```

Execution du script
```Bash
../../../spark-1.3.0-bin-hadoop2.4/bin/spark-submit   --class "ScalaTwitterStreaming"   --master local[4]   /home/cassandra/TB_2015/scala/ScalaTwitterStreaming/target/scala-2.10/ScalaTwitterStreaming-assembly-1.0.jar
```

## 22.03.2015
J'ai reçu les accès à la nouvelle machine virtuelle. Donc j'ai passé mon après-midi à réinstaller les différents package:

### Installation Cassandra
Documentation officielle:
http://www.datastax.com/documentation/cassandra/2.1/cassandra/install/installDeb\_t.html
### Installation de JNA
http://www.datastax.com/documentation/cassandra/2.0/cassandra/install/installJnaDeb.html
### Installation de Git
```Bash
sudo apt-get install git
```
### Installation de Scala
Téléchargement de l’archive sur le site officiel
```Bash
sudo mv scala/ /usr/local/share/
```
Modification du bash profile
```Bash
export SCALA_HOME=/usr/local/share/scala
PATH=$PATH:$SCALA_HOME/bin
```
### Installation de SBT
http://www.scala-sbt.org/release/tutorial/Installing-sbt-on-Linux.html
```Bash
echo "deb http://dl.bintray.com/sbt/debian /" | sudo tee -a /etc/apt/sources.list.d/sbt.list
sudo apt-get update
sudo apt-get install sbt
```
### Installation de Spark
J'ai téléchargé la toute dernière version de Spark (1.3.0)
## 16.03.2015

Lecture d'une très bonne documentation concernant Spark : https://www.gitbook.com/book/databricks/databricks-spark-knowledge-base/details

### Connecter Spark à Cassandra
Documentation : https://github.com/datastax/spark-cassandra-connector

Liste des ports de connexion à Spark : https://spark.apache.org/docs/1.0.1/spark-standalone.html

Pour utiliser les artefacts spark-cassandra-connector, il faut ajouter dans le sbt du projet le lien suivant:
```Scala
libraryDependencies += "com.datastax.spark" %% "spark-cassandra-connector" % "1.2.0-alpha3"
```

## 11.03.2015

Après de multiples et infructueux essaies concernant le faite de lancer un jobs plus complexe sur Spark, j'ai enfin trouvé la solution.

###Voici la solution
Vu le problème que le compilateur me renvoyait, j'ai remarqué qu'il manquait des dépendances à mon jar. J'ai donc utilisé la commande **sbt assembly** qui est un plugin à SBT et qui permet de "Deploy fat JARs" en intégrant au jar toutes les dépendances.

Lien : https://github.com/sbt/sbt-assembly

J'ai du créer dans le dossier **project** un fichier **assembly.sbt** contenant les informations suivantes:
```Scala
addSbtPlugin("com.eed3si9n" % "sbt-assembly" % "0.13.0")
```
Puis j'ai modifié le fichier build.sbt de la façon suivante: 
```Bash
name := "ScalaTwitterStreaming"

version := "1.0"

scalaVersion := "2.10.4"

libraryDependencies ++= Seq(
  "org.apache.spark" %% "spark-core"              % "1.2.1" % "provided",
  "org.apache.spark" %% "spark-streaming"         % "1.2.1" % "provided",
  "org.apache.spark" %% "spark-streaming-twitter" % "1.2.1")

libraryDependencies += "org.twitter4j" % "twitter4j-stream" % "3.0.3"

libraryDependencies += "org.twitter4j" % "twitter4j-core" % "3.0.3"
```

Le package spark-streaming-twitter n'est pas "provided" comme les packages spark-streaming et spark-core. Il va donc l'inclure dans le jar. Car les méthodes manquantes, c'est-à-dire TwitterUtils, font partie du package spark-streaming-twitter.

J'ai ensuite exécuté la commande suite pour lancer le job:
```Bash
../../spark-1.2.1-bin-hadoop2.4/bin/spark-submit   --class "ScalaTwitterStreaming"   --master local[4]   /home/mcaraccio/TB_2015/ScalaTwitterStreaming/target/scala-2.10/ScalaTwitterStreaming-assembly-1.0.jar 
```
## 10.03.2015

### **Exemple plus simple**
Exemple repris de : http://spark.apache.org/docs/1.2.1/quick-start.html

#### Fichier SBT
```
 name := "ScalaTwitterStreaming"
 
 version := "1.0"
 
 scalaVersion := "2.10.4"
 
 libraryDependencies += "org.apache.spark" %% "spark-core" % "1.2.1"
 
 libraryDependencies += "org.apache.spark" % "spark-streaming_2.10" % "1.2.1"    
 
 libraryDependencies += "org.apache.spark" % "spark-streaming-twitter_2.10" % "1.2.1"
```

#### Fichier Scala
```Scala
 /* SimpleApp.scala */
 import org.apache.spark.SparkContext
 import org.apache.spark.SparkContext._
 import org.apache.spark.SparkConf
 
 object ScalaTwitterStreaming {
   def main(args: Array[String]) {
     val logFile = "/home/mcaraccio/spark-1.2.1-bin-hadoop2.4/README.md" // Should be some file on your system
     val conf = new SparkConf().setAppName("Simple Application")
     val sc = new SparkContext(conf)
     val logData = sc.textFile(logFile, 2).cache()
     val numAs = logData.filter(line => line.contains("a")).count()
     val numBs = logData.filter(line => line.contains("b")).count()
     println("Lines with a: %s, Lines with b: %s".format(numAs, numBs))
   }
 }
```

#### Je soumets le programme à Spark
```Bash
 ../../spark-1.2.1-bin-hadoop2.4/bin/spark-submit \
   --class "ScalaTwitterStreaming" \
   --master local[4] \
   target/scala-2.10/scalatwitterstreaming_2.10-1.0.jar
```

#### Résultat --> OK
```Bash
Lines with a: 60, Lines with b: 29
```

### Exemple TwitterPopularTags
#### ScalaTwitterStreaming.scala
```Scala
 package org.apache.spark.examples.streaming
 
 import org.apache.spark.streaming.{Seconds, StreamingContext}
 import StreamingContext._
 import org.apache.spark.SparkContext._
 import org.apache.spark.streaming.twitter._
 import org.apache.spark.SparkConf
 import org.apache.spark.streaming.StreamingContext._
 
 import org.apache.spark.streaming.Seconds
 import org.apache.spark.streaming.StreamingContext
 
 import twitter4j.TwitterFactory
 import twitter4j.auth.AccessToken
 
 /**
  * Calculates popular hashtags (topics) over sliding 10 and 60 second windows from a Twitter
  * stream. The stream is instantiated with credentials and optionally filters supplied by the
  * command line arguments.
  *
  * Run this on your local machine as
  *
  */
 object ScalaTwitterStreaming {
   def main(args: Array[String]) {
    
     val filters = args
     // Set the system properties so that Twitter4j library used by twitter stream
     // can use them to generat OAuth credentials
     System.setProperty("twitter4j.oauth.consumerKey", "MCrQfOAttGZnIIkrqZ4lQA9gr")
     System.setProperty("twitter4j.oauth.consumerSecret", "5NnYhhGdfyqOE4pIXXdYkploCybQMzFJiQejZssK4a3mNdkCoa")
     System.setProperty("twitter4j.oauth.accessToken", "237197078-6zwzHsuB3VY3psD5873hhU3KQ1lSVQlOXyBhDqpG")
     System.setProperty("twitter4j.oauth.accessTokenSecret", "UIMZ1aD06DObpKI741zC8wHZF8jkj1bh02Lqfl5cQ76Pl")
 
     val sparkConf = new SparkConf().setMaster("local[4]").setAppName("ScalaTwitterStreaming")
     val ssc = new StreamingContext(sparkConf, Seconds(10))
     val stream = TwitterUtils.createStream(ssc, None)
 
     val hashTags = stream.flatMap(status => status.getText.split(" ").filter(_.startsWith("#")))
       
     val topCounts60 = hashTags.map((_, 1)).reduceByKeyAndWindow(_ + _, Seconds(60))
                      .map{case (topic, count) => (count, topic)}
                      .transform(_.sortByKey(false))
 
     val topCounts10 = hashTags.map((_, 1)).reduceByKeyAndWindow(_ + _, Seconds(10))
                      .map{case (topic, count) => (count, topic)}
                      .transform(_.sortByKey(false))
 
 
     // Print popular hashtags
     topCounts60.foreachRDD(rdd => {
       val topList = rdd.take(10)
       println("\nPopular topics in last 60 seconds (%s total):".format(rdd.count()))
       topList.foreach{case (count, tag) => println("%s (%s tweets)".format(tag, count))}
     })
 
     topCounts10.foreachRDD(rdd => {
       val topList = rdd.take(10)
       println("\nPopular topics in last 10 seconds (%s total):".format(rdd.count()))
       topList.foreach{case (count, tag) => println("%s (%s tweets)".format(tag, count))}
     })
 
     ssc.start()
     ssc.awaitTermination()
   }
 }
```

#### build.sdt
```Bash
 name := "ScalaTwitterStreaming"
 
 version := "1.0"
 
 scalaVersion := "2.10.4"
 
 libraryDependencies += "org.apache.spark" %% "spark-core" % "1.2.1"
 
 libraryDependencies += "org.apache.spark" %% "spark-streaming" % "1.2.1"
 
 libraryDependencies += "org.apache.spark" % "spark-mllib_2.10" % "1.2.1"
 
 libraryDependencies += "org.apache.spark" % "spark-streaming_2.10" % "1.2.1"    
 
 libraryDependencies += "org.apache.spark" % "spark-streaming-twitter_2.10" % "1.2.1"
 
 libraryDependencies += "org.twitter4j" % "twitter4j-stream" % "3.0.3"
 
 libraryDependencies += "org.twitter4j" % "twitter4j-core" % "3.0.3"
 
 //mainClass in (Compile, packageBin) := Some("ScalaTwitterStreaming.main")
 
 //mainClass in (Compile, run) := Some("ScalaTwitterStreaming.main")
```

#### Execution locale
```Bash
sbt run
```
#### Résultat --> OK
```Bash
 Popular topics in last 60 seconds (580 total):
 #KCA (14 tweets)
 #BJPFooledHindus4Vote (9 tweets)
 #كأس_الملك (4 tweets)
 #TFB (4 tweets)
 #VoteDebbyRyan (4 tweets)
 #VoteGrantGustin (4 tweets)
 #Deals (3 tweets)
 #followme (3 tweets)
 #Suriye (3 tweets)
 #butteredup (3 tweets)
```

Par contre il y a un problème quand je lance l’application sur Spark avec la commande suivante :
```Bash
 ../../spark-1.2.1-bin-hadoop2.4/bin/spark-submit \
   --class "ScalaTwitterStreaming" \
   --master local[4] \
   /home/mcaraccio/TB_2015/ScalaTwitterStreaming/target/scala-2.10/scalatwitterstreaming_2.10-1.0.jar
```

#### Erreur obtenu
```Bash
Exception in thread "main" java.lang.NoClassDefFoundError: org/apache/spark/streaming/twitter/TwitterUtils$
at ScalaTwitterStreaming$.main(ScalaTwitterStreaming.scala:35)
at ScalaTwitterStreaming.main(ScalaTwitterStreaming.scala)
at sun.reflect.NativeMethodAccessorImpl.invoke0(Native Method)
at sun.reflect.NativeMethodAccessorImpl.invoke(NativeMethodAccessorImpl.java:57)
at sun.reflect.DelegatingMethodAccessorImpl.invoke(DelegatingMethodAccessorImpl.java:43)
at java.lang.reflect.Method.invoke(Method.java:606)
at org.apache.spark.deploy.SparkSubmit$.launch(SparkSubmit.scala:358)
at org.apache.spark.deploy.SparkSubmit$.main(SparkSubmit.scala:75)
at org.apache.spark.deploy.SparkSubmit.main(SparkSubmit.scala)
Caused by: java.lang.ClassNotFoundException: org.apache.spark.streaming.twitter.TwitterUtils$
at java.net.URLClassLoader$1.run(URLClassLoader.java:366)
at java.net.URLClassLoader$1.run(URLClassLoader.java:355)
at java.security.AccessController.doPrivileged(Native Method)
	at java.net.URLClassLoader.findClass(URLClassLoader.java:354)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:425)
	at java.lang.ClassLoader.loadClass(ClassLoader.java:358)
... 9 more
```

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