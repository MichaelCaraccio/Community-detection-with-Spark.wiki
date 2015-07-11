# 22.05.2015
## A faire
Mettre des exemples de tweets intéressants.
Créer une liste de mots pour filtrer les tweets
Lors de la récupération de tweets, il faut  nettoyer les tweets : émotion, url, etc
Comment créer le corpus d'entraînement ou partir de rien?


### 11:00
Lecture du document http://doc.rero.ch/record/209041/files/TB_20beck.pdf traitant d’un sujet similaire à celui que je dois faire.

### Définition d’une communication
- Doit être bidirectionnelle
- Un certain nombre d’échange
- Un ratio entre réception/envoie supérieur à 0

### Calcul des distances entre les tweets
Une des possibilités de regrouper les tweets serais de calculer leur distance par similarité entre deux tweets. La méthode de calcul de distance de Jaccard améliorée permet de faire cela. La distance est égale à 0 si les ensembles des mots sont identiques (à l’ordre des mots près) et est égale à 1 si les deux ensembles n’ont aucun mot en commun.

**source** : http://www.xploorew.com/VSST/Seminaire/12-Ajaccio/Session-2/STOICA.pdf


**Différents algorithmes**
sources: 	http://isdm.univ-tln.fr/PDF/isdm25/Mazzoni_TICE2006.pdf
			http://fr.wikipedia.org/wiki/Analyse_des_r%C3%A9seaux_sociaux
			http://www.researchgate.net/profile/Cecile_Bothorel/publication/249012743_Dtection_et_visualisation_des_communauts_dans_les_rseaux_sociaux_augments/links/0046351e3b1e52551e000000.pdf
			http://www.r-bloggers.com/cluster-your-twitter-data-with-r-and-k-means/
			http://aimotion.blogspot.ch/2010/02/playing-with-twitter-data-final.html
			https://chimpler.wordpress.com/2014/07/11/segmenting-audience-with-kmeans-and-voronoi-diagram-using-spark-and-mllib/


**Centralité d'intermédiarité**
Le degré auquel est lié un individu aux autres individus du réseau social; la force avec laquelle un nœud est directement connecté aux autres nœuds qui ne sont pas nécessairement directement connectés les uns avec les autres; une intermédiarité; une liaison; un pont. En somme, c'est le nombre de gens auxquels une personne est connectée de façon indirecte, via ses liens directs.

# Algorithmes non supervisé
Utile lorsque nous ne connaissons pas les classes à l’avance. Kmeans est utilisé pour le clustering. 
Streaming KMeans de la librairie MLlib de Spark : https://spark.apache.org/docs/latest/mllib-clustering.html#streaming-k-means
	
### Algorithmes de distances
#### Jaccard
Le calcul de distance ce fera avec l’algorithme de Jaccard qui permet de distinguer les dissemblances entre deux textes. http://matpalm.com/resemblance/jaccard_coeff/ :

Permet de donner un indice de similitude entre deux textes :
	One Stop Bakery, 1304 High St Rd, Wantirna, VIC, 3152 and 
	One Stop Bakery, 1304 High Street Rd, Wantirna South, VIC, 3152

#### Mllib
https://spark.apache.org/docs/latest/mllib-feature-extraction.html
http://ws4jdemo.appspot.com/


# 21.05.2015

## GraphX

10:00 
Lecture de programming guide de graphx
https://spark.apache.org/docs/latest/graphx-programming-guide.html

Quelques exemple :

(JAVA) https://github.com/amplab/graphx/blob/master/examples/src/main/scala/org/apache/spark/examples/CassandraTest.scala

RDV ?
Liste de mots

plusieurs personnes
Ajouter mots dans discussion entre personnes

Classification selon mots de discussion entre deux personnes

But pour la prochaine fois :

Trouver différentes façons de classifier les communications entre deux ou plusieurs personnes. Par exemple les mots (qui peuvent être regrouper par centre d’intérêt, par type de discussion, etc etc, peut être partir sur d’autres critère que des mots?? )
Partie conception, définir les entrées et les sorties de ces classes, mais aussi la méthodologie de classification.

A quelle fréquence faut-il mettre à jour la classification?