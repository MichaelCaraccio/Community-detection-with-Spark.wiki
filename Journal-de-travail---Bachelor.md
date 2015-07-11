# JUILLET 2015

# 11.07.2015
response time on twitter
http://www.jeffreynichols.com/papers/response-time-icwsm-2013.pdf

http://simplymeasured.com/blog/2013/08/22/twitter-metrics-defined-response-time/#i.1v3cj6x15nbcvp

# 09.07.2015
Résumé des performances entre standalone et cluster (LDA, ou autre processus)

tableau de gains, etc

Formations de corpus 


!! suppression des données temporaire


Affichage uniqumen d’un seul topic (ou mettre en surlignage dans le tableau)

Limitation aux niveaux des données, stockages, traitement, pour ne pas submerger les machines d’anciens tweets.
Travailler su rune fenetre de 30jours
# 05.07.2015
Acquisitions des données depuis un serveur web en PHP

1. Impossible d’installer en local sur ma machine
2. Installation sur mon serveur personnel (mcaraccio.ch)
- J’ai suivi la procédure du site suivant pour pouvoir installer un driver permettant d’acquérir des données depuis Cassandra:
- https://code.google.com/a/apache-extras.org/p/cassandra-pdo/
- Le problème c’est que l’adresse de ma machine virtuelle qui contient cassandra est derrière un VPN… impossible d’y accéder depuis php.

3. Installation de cassandra-pdo sur le serveur contenant cassandra (157.26.83.16)
3.1 Guide d’installation : https://code.google.com/a/apache-extras.org/p/cassandra-pdo/
-> ne fonctionne pas. Je ne comprends pas pourquoi car tout est correct…
-> Je me penche sur un Fork de ce projet (qui est en faite deprécié)
4 Installation du fork : YACassandraPDO
-> https://github.com/Orange-OpenSource/YACassandraPDO
Je suis toutes les procédures :
0. Installation d’apache
1. Installation de Thrift : http://thrift.apache.org/docs/BuildingFromSource
2. Clone du git et installation : 
$ phpize
$ ./configure
$ make
$ sudo make install 
3. Je dois ajouter l’extension dans l’ini d’apache:
3.1 Pour cela je me rends sur : http://157.26.83.16/phpinfo.php Je trouve ainsi le lien vers l’ini:
-> /etc/php5/apache2/php.ini 
3.2 j’ajoute : extension=pdo_cassandra.so
3.3 Problème qui se resous sur ce site : http://stackoverflow.com/questions/14337729/installing-thrift-and-pdo-module-for-cassandra-on-fedora-17
3.4 Donc création du fichier :
—> cd /etc/php5/conf.d/
—> sudo nano pdo_cassandra.ini
—> ajout de la ligne  extension=pdo_cassandra.so
—> sudo service apache2 restart

4. PHP-DRIVER
Ca ne fonctionne toujours pas, donc je me dirige vers le driver de Datastax (qui était bien évidemment le choix le plus logique)
4.1 Installation des prerecquis comme indiquer sur leur page
4.2 Important : installation des drivers c c++ : http://downloads.datastax.com/cpp-driver/ubuntu/14.04/
—> sudo wget -r http://downloads.datastax.com/cpp-driver/ubuntu/14.04/
—> sudo dpkg -i *.deb
4.3 Installation de php-driver
—> cd php-driver/
—> sudo pecl install ext/package.xml
—> sudo nano /etc/php5/apache2/php.ini
—> ajout de : extension=cassandra.so
—> sudo service apache2 restart

RESULTAT: http://157.26.83.16/data.php

# 04.07.2015
CREATE TABLE twitter.communities (
t int,
sg int,
com_id bigint,
src_id bigint,
dst_id bigint,
attr bigint,
lda text,
PRIMARY KEY (t, sg,com_id, attr)
)

CREATE TABLE twitter.lda (
t int,
sg int,
n_topic int,
words text,
PRIMARY KEY (t,sg, n_topic))
# 03.07.2015
LDA sur les sous-graphes puis stockage de l’information dans cassandra. La solution de stocker les informations dans des fichiers JSON est trop bordélique car elle stocke les informations sur un nombre de fichier indéfinie et surtout des fichiers non-renommable et stockage trop long / lecture trop longue.

# JUIN 2015

# 26.06.2015
Modification de cassandra (addresse ip rpc, etc)
# 24.06.2015
Résolution de bugs - GC overheap

Problème avec le sc.parallelize est résolu, apparement faut avoir un for de taille prédéfini… il n’aime pas les iterateurs.

Correction du premier LDA a effectué. On regroupe tout les tweets dans le meme arraybuffer, puis on le traite directement.

Puis pour les RDD qui suivront, on les traiteras par block. Pour économiser le cout.
# 22.06.2015
Travail sur des valeurs entrée à la main.
# 21.06.2015
## DESC SCHEMA

CREATE KEYSPACE twitter WITH replication = {'class': 'SimpleStrategy', 'replication_factor': '1'}  AND durable_writes = true;

CREATE TABLE twitter.user_filtered (
    user_local_id bigint PRIMARY KEY,
    user_follow_count int,
    user_friends_count int,
    user_lang text,
    user_name text,
    user_screen_name text,
    user_status_count int,
    user_twitter_id bigint
) WITH bloom_filter_fp_chance = 0.01
    AND caching = '{"keys":"ALL", "rows_per_partition":"NONE"}'
    AND comment = ''
    AND compaction = {'min_threshold': '4', 'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy', 'max_threshold': '32'}
    AND compression = {'sstable_compression': 'org.apache.cassandra.io.compress.LZ4Compressor'}
    AND dclocal_read_repair_chance = 0.1
    AND default_time_to_live = 0
    AND gc_grace_seconds = 864000
    AND max_index_interval = 2048
    AND memtable_flush_period_in_ms = 0
    AND min_index_interval = 128
    AND read_repair_chance = 0.0
    AND speculative_retry = '99.0PERCENTILE';

CREATE TABLE twitter.users_communicate (
    tweet_id bigint,
    user_send_local_id bigint,
    user_dest_id bigint,
    user_send_twitter_id bigint,
    PRIMARY KEY (tweet_id, user_send_local_id, user_dest_id)
) WITH CLUSTERING ORDER BY (user_send_local_id ASC, user_dest_id ASC)
    AND bloom_filter_fp_chance = 0.01
    AND caching = '{"keys":"ALL", "rows_per_partition":"NONE"}'
    AND comment = ''
    AND compaction = {'min_threshold': '4', 'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy', 'max_threshold': '32'}
    AND compression = {'sstable_compression': 'org.apache.cassandra.io.compress.LZ4Compressor'}
    AND dclocal_read_repair_chance = 0.1
    AND default_time_to_live = 0
    AND gc_grace_seconds = 864000
    AND max_index_interval = 2048
    AND memtable_flush_period_in_ms = 0
    AND min_index_interval = 128
    AND read_repair_chance = 0.0
    AND speculative_retry = '99.0PERCENTILE';

CREATE TABLE twitter.tweet_filtered (
    tweet_id bigint,
    user_local_id bigint,
    tweet_create_at text,
    tweet_retweet text,
    tweet_text text,
    user_twitter_id bigint,
    PRIMARY KEY (tweet_id, user_local_id)
) WITH CLUSTERING ORDER BY (user_local_id ASC)
    AND bloom_filter_fp_chance = 0.01
    AND caching = '{"keys":"ALL", "rows_per_partition":"NONE"}'
    AND comment = ''
    AND compaction = {'min_threshold': '4', 'class': 'org.apache.cassandra.db.compaction.SizeTieredCompactionStrategy', 'max_threshold': '32'}
    AND compression = {'sstable_compression': 'org.apache.cassandra.io.compress.LZ4Compressor'}
    AND dclocal_read_repair_chance = 0.1
    AND default_time_to_live = 0
    AND gc_grace_seconds = 864000
    AND max_index_interval = 2048
    AND memtable_flush_period_in_ms = 0
    AND min_index_interval = 128
    AND read_repair_chance = 0.0
    AND speculative_retry = '99.0PERCENTILE';
# 16.06.2015
# LDA terminé (il me semble)

## Quelques petits problèmes avec SQL
http://mechanics.flite.com/blog/2013/11/05/breaking-down-the-cql-where-clause/

# SaveToCassandra
Changement du SBT dans ce projet, pour voir si il supporte une version plus récente de twitter4j

# FinalProject - Seconde application
- Création du projet
- Création dynamique des graphes toutes les 10 secondes


## Lancer GraphxTesting
../../../spark-1.4.0-bin-hadoop2.4/bin/spark-submit   --class "GraphxTesting" /home/cassandra/TB_2015/scala/GraphxTesting/target/scala-2.10/GraphxTesting-assembly-1.0.jar

## Lancer FinalProject
../../../spark-1.4.0-bin-hadoop2.4/bin/spark-submit   --class "FinalProject" /home/cassandra/TB_2015/scala/FinalProject/target/scala-2.10/FinalProject-assembly-1.0.jar
# 15.06.2015
LDA toute la journée

Pas mal de problème rencontré avec le langage Scala
# 11.06.2015
# Création de la nouvelle base de données
CREATE TABLE twitter.users_communicate ( 
	tweet_id bigint, 
	user_send_twitter_id bigint, 
	user_send_local_id bigint,
	user_dest_id bigint, 
	PRIMARY KEY ((tweet_id), user_send_local_id, user_dest_id)) ;

CREATE TABLE twitter.user_filtered (
    user_twitter_id bigint,
    user_local_id bigint,
	user_name text,
	user_lang text,
	user_follow_count int,
	user_friends_count int,
	user_screen_name text,
	user_status_count int,
	PRIMARY KEY (user_local_id)) ;
	
CREATE TABLE twitter.tweet_filtered2 (
    tweet_id bigint,
    user_twitter_id bigint,
    user_local_id bigint,
    tweet_create_at text,
    tweet_retweet text,
    tweet_text text,
	PRIMARY KEY (tweet_id , user_local_id)) ;

Ce changement est du au fait que les id twitter des utilisateurs n’était pas forcement présent. Il faut donc utilise l’algorithme de hachage pour pouvoir créer un identifiant unique sur 64 bits. 

En effet, un VertexID est de 64 bits : https://spark.apache.org/docs/0.9.1/api/graphx/index.html#org.apache.spark.graphx.package

VertexId = Long
A 64-bit vertex identifier that uniquely identifies a vertex within a graph.

J’ai au passage, changé les clés primaire des tables et mis des types bigint a certain champs.


# 10.06.2015
# Hashage

Problème avec les vertexID des Vertices. En effet, pour créer un vertice, il est obligatoire d’y passé une variable de type long. Pour cela, j’ai du chercher un algorithme de hachage permettant de générer un tel code à partir du screen name de l’utilisateur.

## Algorithme utilisé
http://en.wikipedia.org/wiki/MurmurHash
http://mogproject.blogspot.ch/2015/06/implement-murmurhash-in-scala.html

# 09.06.2015
# Implementations

Changement dans la méthode de KCore Decomposition. J’ai modifié la méthode pour que celle-ci supprime toutes les edges ne possédants pas un certain nombre de vertices. Puis le graph doit être mis à jour pour contenir uniquement les nouveaux éléments (edges et vertices). Pour cela, j’ai utilisé la méthode SubGraph qui permet de mettre de condition sur le les edges et vertices du graph et de retourner un nouveau graph.

# Mllib
Pour des questions de performances, il était recommander d’installer netlib-java. et jblas. C’est ce que j’ai fais en l’incluant dans SBT :

libraryDependencies += "com.github.fommil.netlib" % "all" % "1.1.2" pomOnly()
libraryDependencies += "org.scalanlp" % "jblas" % "1.2.1"

Ainsi que gfortran runtime library à installer :

https://github.com/mikiobraun/jblas/wiki/Missing-Libraries


## Installation
https://github.com/fommil/netlib-java/blob/master/README.md#machine-optimised-system-libraries
## Guide - chapitre dépendances
https://github.com/databricks/pig-on-spark/blob/master/docs/mllib-guide.md
## Guide - installation de gfortran runtime library
https://github.com/mikiobraun/jblas/wiki/Missing-Libraries
# 08.06.2015
# Premier pas avec mllib
## LDA

Implémentation de l’algorithme en me basant sur l’exemple suivante :
https://gist.github.com/jkbradley/ab8ae22a8282b2c8ce33

Documentation : http://spark.apache.org/docs/latest/mllib-clustering.html#latent-dirichlet-allocation-lda

Exemple : https://github.com/apache/spark/blob/master/examples/src/main/scala/org/apache/spark/examples/mllib/LDAExample.scala

## Résultat obtenu
Call getTweetsContentFromEdge
15/06/08 10:25:11 INFO Cluster: New Cassandra host /127.0.0.1:9042 added
15/06/08 10:25:11 INFO CassandraConnector: Connected to Cassandra cluster: Test Cluster
15/06/08 10:25:11 INFO CassandraConnector: Disconnected from Cassandra cluster: Test Cluster
15/06/08 10:25:11 INFO Cluster: New Cassandra host /127.0.0.1:9042 added
15/06/08 10:25:11 INFO CassandraConnector: Connected to Cassandra cluster: Test Cluster
Elapsed time: 4.80278487 seconds
Hiii @kylixcheng cxihui __chaien__ @ Tomyam Town 
RT @JessStevenHughe: SIGNED COPIES of the exciting historical THE SIGN OF THE EAGLE @ Hastings 101 Best Ave. Coeur d'Alene, ID ?
RT @startupptbo: An entrepreneur-led initiative to build #ptbo into a vibrant startup community. Join us @WHISKEYCLUBPTBO June 9 @ 3! http:?
RT @SnapchatSwitch: Like swapping snapchats? then go here @  
RT @GHOSTRASCAL: aladdin is the hottest disney prince dont @ me
O'Canada; 5 stunning stats about college debt  via @CNNMoney @ 
RT @mpiimpiii: Launching Peta Rute Angkot Kota Bogor @ Balaikota #orientasicpnsbig
RT @ValeMadre3: @ all ER kids  
\\ @dangithood // layout and @ name ?
@sun__kisst @BginsWithaDream lol @ you Michael had a skin disease he needed to do that
RT @unctadwif: Did you know? #Gambia signed 24 IIAs + 19 #investment related instruments - Find texts @  ?
Listen to City fish ft Kanvas -Done it b4 by kanvas5 @djskee @DJMLK @djplugg @DJ_Kepi @djwinn727 @djchophead @ 
RT @MatreshkaCats: Mr Kwon @ ?????? 
We will be sporting our @RESEquine Polos this weekend @ Dressage at Thomet! #TeamRES  #equinehour #dressage 
RT @ERUPTION23: A proud day. A proud moment.
#ViceRylle #Vhong #Bodyguard #ProudToBeMe ??? @ #ProudToBeMe 
-
Cuties ????
#???_????????? #???_?????? 
@haya_abdulsalam @fara7_alsarraf @ Haya & Farah ?. 
1st #chiparksmovies tonight(6/4): Space Jam @ #BronchoBillyPark [312.742.7802] Begins @ dusk Movies #InTheParks supported by @BofA_Community
RT @EXOfanbase_Int: 150604 #EXO CHANYEOL @ SM Building tonight
OP said that he flew out of the building

cr: yixinqins ?
First attempt. Thank you for the recipe @afiqnzm ??? @ Dapur Ibu 
RT @karinbadx: Fav if you would wear? 
Get yours @ 
 
RT @againstbankers: Military Industrial Complex sponsored by your local central bank the Federal Reserve via your government! ?
Come help a huge supporter of @trevianpolo June 8 @ Indian Hill Park. @BBQ4GregK @illpolo @AthleticsNTHS 
@ welcome 90GANGS @JUNGTALZ
RT @zaynshyung: @redlouvelvet @royaIniaz @wonhohyung And i tweet whatever the fuck i want, didnt u come @ me bc i was saying louis is ugly ?
RT @ellaviolettta: cuties @ clee pop up on carnaby street 
Click To Give @ The Rainforest Site  via @po_st
@Whois_josh Next FRIDAY is #DontBeLazy the only dance party where you can wear WORKOUT CLOTHES @ Portage Theater [4050 n Milwaukee]18+
RT @filming_chicago: Thu June 4: #chiraq @ 7611 S Peoria, 6052 S Calumet Ave; also 2nite may be @ 6331 S Elizabeth;Imperfections @ 12 N Eli?
RT @phargus335: The guide to being thirsty 
1. @ women all day
2. Get walked all over by a woman
3. Keep coming back for more when she bloc?
@MadsOfGlobe tattoo @ home
@WINNEROT5EVER # hard work @ need's @ will change
RT @GenesisChurchTV: Are you ready for the epicness?!?! One Epic Summer begins this weekend! 9:29 and 11:01! @ Genesis Church ?
@PINk_RoseMarie Next FRIDAY is #DontBeLazy the only dance party where you can wear WORKOUT CLOTHES @ Portage Theater [4050 n Milwaukee]18+
RT @_tyabc123: Baybay gurl?????? @bbywolf666  

vocabArray

Word: june   Count: 3
Word: this   Count: 2
Word: signed   Count: 2
Word: only   Count: 2
Word: come   Count: 2
Word: begins   Count: 2
Word: building   Count: 2
Word: portage   Count: 2
Word: will   Count: 2
Word: proud   Count: 2
Word: party   Count: 2
Word: clothes   Count: 2
Word: next   Count: 2
Word: friday   Count: 2
Word: theater   Count: 2
Word: workout   Count: 2
Word: your   Count: 2
Word: dance   Count: 2
Word: wear   Count: 2
Word: cuties   Count: 2
Word: that   Count: 2
Word: where   Count: 2
Word: space   Count: 1
Word: guide   Count: 1
Word: carnaby   Count: 1
Word: click   Count: 1
Word: town   Count: 1
Word: stunning   Count: 1
Word: here   Count: 1
Word: vibrant   Count: 1
Word: balaikota   Count: 1
Word: iias   Count: 1
Word: complex   Count: 1
Word: initiative   Count: 1
Word: best   Count: 1
Word: louis   Count: 1
Word: women   Count: 1
Word: dressage   Count: 1
Word: first   Count: 1
Word: reserve   Count: 1
Word: over   Count: 1
Word: farah   Count: 1
Word: dapur   Count: 1
Word: genesis   Count: 1
Word: welcome   Count: 1
Word: instruments   Count: 1
Word: angkot   Count: 1
Word: peta   Count: 1
Word: disease   Count: 1
Word: coeur   Count: 1
Word: join   Count: 1
Word: disney   Count: 1
Word: rute   Count: 1
Word: change   Count: 1
Word: supporter   Count: 1
Word: kanvas   Count: 1
Word: build   Count: 1
Word: layout   Count: 1
Word: thank   Count: 1
Word: when   Count: 1
Word: sporting   Count: 1
Word: flew   Count: 1
Word: into   Count: 1
Word: fish   Count: 1
Word: recipe   Count: 1
Word: whatever   Count: 1
Word: yours   Count: 1
Word: texts   Count: 1
Word: supported   Count: 1
Word: eagle   Count: 1
Word: baybay   Count: 1
Word: woman   Count: 1
Word: cxihui   Count: 1
Word: historical   Count: 1
Word: walked   Count: 1
Word: yixinqins   Count: 1
Word: bank   Count: 1
Word: weekend   Count: 1
Word: back   Count: 1
Word: city   Count: 1
Word: polos   Count: 1
Word: about   Count: 1
Word: startup   Count: 1
Word: related   Count: 1
Word: listen   Count: 1
Word: tattoo   Count: 1
Word: hastings   Count: 1
Word: tweet   Count: 1
Word: help   Count: 1
Word: would   Count: 1
Word: rainforest   Count: 1
Word: michael   Count: 1
Word: huge   Count: 1
Word: kota   Count: 1
Word: federal   Count: 1
Word: military   Count: 1
Word: launching   Count: 1
Word: bogor   Count: 1
Word: calumet   Count: 1
Word: also   Count: 1
Word: dusk   Count: 1
Word: needed   Count: 1
Word: clee   Count: 1
Word: industrial   Count: 1
Word: give   Count: 1
Word: movies   Count: 1
Word: chanyeol   Count: 1
Word: kwon   Count: 1
Word: coming   Count: 1
Word: saying   Count: 1
Word: ugly   Count: 1
Word: summer   Count: 1
Word: kids   Count: 1
Word: keep   Count: 1
Word: find   Count: 1
Word: ready   Count: 1
Word: epic   Count: 1
Word: hard   Count: 1
Word: church   Count: 1
Word: aladdin   Count: 1
Word: college   Count: 1
Word: name   Count: 1
Word: swapping   Count: 1
Word: site   Count: 1
Word: skin   Count: 1
Word: work   Count: 1
Word: home   Count: 1
Word: local   Count: 1
Word: then   Count: 1
Word: street   Count: 1
Word: haya   Count: 1
Word: sponsored   Count: 1
Word: said   Count: 1
Word: debt   Count: 1
Word: indian   Count: 1
Word: more   Count: 1
Word: tomyam   Count: 1
Word: copies   Count: 1
Word: ??????   Count: 1
Word: exciting   Count: 1
Word: hottest   Count: 1
Word: prince   Count: 1
Word: like   Count: 1
Word: tonight   Count: 1
Word: didnt   Count: 1
Word: fuck   Count: 1
Word: hiii   Count: 1
Word: thirsty   Count: 1
Word: being   Count: 1
Word: hill   Count: 1
Word: dont   Count: 1
Word: sign   Count: 1
Word: stats   Count: 1
Word: central   Count: 1

tokenized

WrappedArray(chanyeol, building, tonight, said, that, flew, building, yixinqins)
WrappedArray(first, thank, recipe, dapur)
WrappedArray(would, yours)
WrappedArray(military, industrial, complex, sponsored, your, local, central, bank, federal, reserve, your)
WrappedArray(come, help, huge, supporter, june, indian, hill)
WrappedArray(welcome)
WrappedArray(tweet, whatever, fuck, didnt, come, saying, louis, ugly)
WrappedArray(cuties, clee, carnaby, street)
WrappedArray(click, give, rainforest, site)
WrappedArray(next, friday, only, dance, party, where, wear, workout, clothes, portage, theater)
WrappedArray(june, calumet, also)
WrappedArray(guide, being, thirsty, women, walked, over, woman, keep, coming, back, more, when)
WrappedArray(tattoo, home)
WrappedArray(hard, work, will, change)
WrappedArray(ready, epic, summer, begins, this, genesis, church)
WrappedArray(next, friday, only, dance, party, where, wear, workout, clothes, portage, theater)
WrappedArray(baybay)
WrappedArray(hiii, cxihui, tomyam, town)
WrappedArray(signed, copies, exciting, historical, sign, eagle, hastings, best, coeur)
WrappedArray(initiative, build, into, vibrant, startup, join, june)
WrappedArray(like, swapping, then, here)
WrappedArray(aladdin, hottest, disney, prince, dont)
WrappedArray(stunning, stats, about, college, debt)
WrappedArray(launching, peta, rute, angkot, kota, bogor, balaikota)
WrappedArray(kids)
WrappedArray(layout, name)
WrappedArray(michael, skin, disease, needed, that)
WrappedArray(signed, iias, related, instruments, find, texts)
WrappedArray(listen, city, fish, kanvas)
WrappedArray(kwon, ??????)
WrappedArray(will, sporting, polos, this, weekend, dressage)
WrappedArray(proud, proud)
WrappedArray(cuties, haya, farah)
WrappedArray(space, begins, dusk, movies, supported)

vocabArray

that
where
space
guide
carnaby
click
town
stunning
here
vibrant
balaikota
iias
complex
initiative
best
louis
women
dressage
first
reserve
over
farah
dapur
genesis
welcome
instruments
angkot
peta
disease
coeur
join
disney
rute
change
supporter
kanvas
build
layout
thank
when
sporting
flew
into
fish
recipe
whatever
yours
texts
supported
eagle
baybay
woman
cxihui
historical
walked
yixinqins
bank
weekend
back
city
polos
about
startup
related
listen
tattoo
hastings
tweet
help
would
rainforest
michael
huge
kota
federal
military
launching
bogor
calumet
also
dusk
needed
clee
industrial
give
movies
chanyeol
kwon
coming
saying
ugly
summer
kids
keep
find
ready
epic
hard
church
aladdin
college
name
swapping
site
skin
work
home
local
then
street
haya
sponsored
said
debt
indian
more
tomyam
copies
??????
exciting
hottest
prince
like
tonight
didnt
fuck
hiii
thirsty
being
hill
dont
sign
stats
central

vocab

(michael,71)
(angkot,26)
(hastings,66)
(stunning,7)
(find,94)
(city,59)
(name,101)
(huge,72)
(launching,76)
(women,16)
(needed,81)
(bogor,77)
(calumet,78)
(yixinqins,55)
(thirsty,127)
(cxihui,52)
(stats,132)
(reserve,19)
(said,112)
(hard,97)
(weekend,57)
(fuck,125)
(texts,47)
(walked,54)
(guide,3)
(recipe,44)
(join,30)
(debt,113)
(coeur,29)
(best,14)
(carnaby,4)
(would,69)
(saying,89)
(flew,41)
(tattoo,65)
(keep,93)
(startup,62)
(ready,95)
(polos,60)
(tweet,67)
(copies,117)
(summer,91)
(site,103)
(local,107)
(dont,130)
(??????,118)
(prince,121)
(chanyeol,86)
(build,36)
(tonight,123)
(dusk,80)
(coming,88)
(yours,46)
(genesis,23)
(industrial,83)
(hottest,120)
(disney,31)
(federal,74)
(tomyam,116)
(balaikota,10)
(peta,27)
(whatever,45)
(work,105)
(central,133)
(that,0)
(dapur,22)
(exciting,119)
(initiative,13)
(bank,56)
(historical,53)
(movies,85)
(sign,131)
(home,106)
(woman,51)
(here,8)
(help,68)
(change,33)
(kota,73)
(aladdin,99)
(listen,64)
(over,20)
(also,79)
(being,128)
(epic,96)
(related,63)
(click,5)
(space,2)
(haya,110)
(vibrant,9)
(kwon,87)
(disease,28)
(then,108)
(baybay,50)
(sporting,40)
(back,58)
(hiii,126)
(fish,43)
(supporter,34)
(give,84)
(louis,15)
(indian,114)
(first,18)
(rainforest,70)
(swapping,102)
(kids,92)
(didnt,124)
(eagle,49)
(clee,82)
(street,109)
(into,42)
(where,1)
(supported,48)
(church,98)
(welcome,24)
(layout,37)
(more,115)
(town,6)
(farah,21)
(dressage,17)
(about,61)
(rute,32)
(thank,38)
(military,75)
(skin,104)
(when,39)
(college,100)
(like,122)
(hill,129)
(kanvas,35)
(sponsored,111)
(iias,11)
(complex,12)
(instruments,25)
(ugly,90)
15/06/08 10:25:16 INFO CassandraConnector: Disconnected from Cassandra cluster: Test Cluster
15/06/08 10:25:16 WARN BLAS: Failed to load implementation from: com.github.fommil.netlib.NativeSystemBLAS
15/06/08 10:25:16 WARN BLAS: Failed to load implementation from: com.github.fommil.netlib.NativeRefBLAS
TOPIC:
that		0.014934048498406979
where		0.014512986589675975
needed		0.007378828900257885
michael		0.007378018758885287
build		0.007376680874458128
disease		0.0073746490344987325
skin		0.0073721513611515075
tonight		0.007371901315702778
sign		0.007371241328016768
being		0.007370972576992536

TOPIC:
where		0.014784689502395627
that		0.01466949974119648
hard		0.007373302785726624
work		0.0073732371316625476
change		0.007372428029675108
sporting		0.0073718553379896815
dressage		0.007370360482226812
weekend		0.00736883405256945
polos		0.007368464575064716
city		0.007367487829513908

TOPIC:
that		0.014673403068050003
where		0.014541816707692846
walked		0.007393221094565228
women		0.007384406898824898
keep		0.007384170113938978
coming		0.007383312026968952
guide		0.00738322814626215
being		0.0073810300629649495
over		0.007380878142495004
when		0.007379217813681217

TOPIC:
where		0.014921158876244242
that		0.014796896119133728
fuck		0.007374404546206682
click		0.007373359608628289
whatever		0.007370896158280008
site		0.0073701892462070305
louis		0.007369964345527217
ugly		0.0073692967950815804
tweet		0.007368304021973694
didnt		0.007368025085196737

TOPIC:
where		0.014836865340691188
that		0.014628245801342638
stunning		0.007375615511061297
site		0.007374651218074813
about		0.007374647641934616
rainforest		0.0073725512067858105
stats		0.007372355179896136
local		0.007371817288824426
bank		0.007371438921258904
debt		0.007370494771709083

TOPIC:
where		0.014801048328422267
that		0.014656308599518372
bank		0.007398627758142411
central		0.007396051568323171
local		0.007394758016185929
federal		0.007391523405050228
reserve		0.007391441456663444
military		0.007390824251648856
industrial		0.00738955695668761
sponsored		0.007389134738074024

TOPIC:
where		0.014834465493231197
that		0.014525175960090344
women		0.007379537238679839
keep		0.007378464397348599
back		0.007378242770354663
over		0.007376738489076629
coming		0.0073766817110267335
guide		0.007376678082002347
walked		0.007374731059617979
didnt		0.007374537002221018

TOPIC:
where		0.01469935192431853
that		0.014671317139394797
local		0.0073833348104882695
federal		0.0073816367972541815
sponsored		0.007381105144380572
central		0.0073810656128299144
industrial		0.007378562949751361
military		0.00737794670470373
cxihui		0.007377610068385929
bank		0.007376109239313753

TOPIC:
that		0.014785146893027857
where		0.01455246676784397
coeur		0.007372849424279267
sign		0.007371504102189507
texts		0.007370330971347292
copies		0.007370042336298147
change		0.007369688318178104
hastings		0.007369674184219039
instruments		0.0073696101781025964
cxihui		0.007369564483770775

TOPIC:
that		0.014718772646221859
where		0.01457397019040706
kota		0.007380336400000912
swapping		0.007380152267936984
bogor		0.007376758173384398
launching		0.0073756604470155175
like		0.007375422448981382
here		0.0073745532518200265
balaikota		0.007374550654116186
angkot		0.007374492140328054

Elapsed time: 1.72032335 seconds



## KCore-Composition


## Propagation algo
https://raw.githubusercontent.com/apache/spark/master/graphx/src/main/scala/org/apache/spark/graphx/lib/LabelPropagation.scala
http://www.opcoast.com/demos/label_propagation/index.html

## TODO
STOP WORDS  : http://www.nltk.org/book/ch02.html
http://stackoverflow.com/questions/13964449/remove-standard-english-language-stop-words-in-stanford-topic-modeling-toolbox
# 05.06.2015
## Topic modeling (LDA)
https://databricks.com/blog/2015/03/25/topic-modeling-with-lda-mllib-meets-graphx.html



## Partition strategy
http://note.yuhc.me/2015/03/graphx-partition-strategy/


## Documentation
### Aide et snipers pour graphe
https://github.com/amplab/graphx/search?utf8=%E2%9C%93&q=triangle

### List, set, flatten, map, flatmap, etc
https://twitter.github.io/scala_school/collections.html

### Vidéos, documentation officiel etc
https://spark.apache.org/documentation.html

### Cours en français
http://cedric.cnam.fr/vertigo/Cours/RCP216/tpGraphesPetitsMondes.html

### Exemple Graphx
http://kzky.hatenablog.com/entry/2014/12/24/graphX_%E5%B0%8E%E5%85%A5
https://databricks.com/blog/2015/04/14/running-spark-graphx-algorithms-on-library-of-congress-subject-heading-skos.html
http://kukuruku.co/hub/algorithms/social-network-analysis-spark-graphx

### Github de AMPLab de Berkeley
https://github.com/amplab
# 04.06.2015
# Implémentation de la partie Cassandra

J’ai créer une classe cassandraUtils qui contient les méthodes suivantes :
- getTweetContentFromID
- getTweetsIDFromUser


Problème avec la seconde méthodes qui fait une requête sur un secondary index…. 

Explication du problème:
http://www.wentnet.com/blog/?p=77

Solution plus ou moins correcte:
http://stackoverflow.com/questions/25124993/how-to-avoid-secondary-indexes-in-cassandra

J’ai donc du détruire la table users_communicate (car impossible à ALTER) et créer la nouvelle table :

CREATE TABLE twitter.users_communicate ( tweet_id text, user_send_id text, user_send_name text, user_dest_name text, PRIMARY KEY (tweet_id, user_send_id));


## Executer GraphxTesting
../../../spark-1.2.0-bin-hadoop2.4/bin/spark-submit   --class "GraphxTesting" /home/cassandra/TB_2015/scala/GraphxTesting/target/scala-2.10/GraphxTesting-assembly-1.0.jar

## Executer SaveCommunicationToCassandra
../../../spark-1.2.0-bin-hadoop2.4/bin/spark-submit   --class "SaveCommunicationToCassandra" /home/cassandra/TB_2015/scala/SaveCommunicationToCassandra/target/scala-2.10/SaveCommunicationToCassandra-assembly-1.0.jar


# 03.06.2015
Implémentation :
- PageRank


Quelques exemple :
https://github.com/apache/spark/tree/master/core/src/test/scala/org/apache/spark/rdd

Le reste des notes se trouve dans le cahier
# 02.06.2015
# Travail effectué
Implémentations des méthodes suivantes:
- Trouver un username suivant un id donné
- Trouver un id suivant l’username donné
- Affiche toutes les relations d’un graph (utilisateur à envoyé un tweet à utilisateur)

# Comment best pratices in Scala
https://wiki.scala-lang.org/display/SW/Tags+and+Annotations

# Problème rencontré
Problème avec le langage Scala. J’ai appris que le type de retour Unit corresponds au type void.
Le cast de variable était aussi un problème.
J’ai appris à créer des classes case. Le constructeur des classes créer supporte pleinement le pattern matching. 

## Classes case
case class Var (name: String)
val x = Var("x")
println(x.name)


## Pattern matching
object MatchTest1 extends Application {
  	def matchTest(x: Int): String = x match {
    		case 1 => "one"
    		case 2 => "two"
    		case _ => "many"
 	}	
  	println(matchTest(3))
}

## Fonctions retournant plusieurs variables 
http://rosettacode.org/wiki/Return_multiple_values
# 01.06.2015
# Outils de visualisation de données

## Visualize streaming machine learning in Spark
https://github.com/freeman-lab/spark-ml-streaming

## http://zeppelin-project.org

## REST job server for Apache Spark
https://github.com/spark-jobserver/spark-jobserver

## Experiments with Ooyala's Spark Job Server
https://github.com/fedragon/spark-jobserver-examples

## REST job server for Spark
https://github.com/fedragon/spark-jobserver

## Plusieurs liens vers des librairies compatibles Spark
https://github.com/onurakpolat/awesome-bigdata
http://spark-packages.org/

# MAI 2015

# 29.05.2015
# Changer le log level de Cassandra dans la console:

Source : http://www.informit.com/articles/article.aspx?p=2169293

Changer le fichier log4jserver.properties.template en log4jserver.properties qui se trouve dans le dossier : /home/cassandra/spark-1.2.0-bin-hadoop2.4/conf/

Puis changer la ligne suivante :
	log4j.rootLogger=INFO,stdout,R
en 
	log4j.rootLogger=ERROR,stdout,R

Ainsi seul les messages d’erreur seront affiché dans la console. Les différents niveau du logger sont :
	TRACE
	DEBUG
	INFO
	WARN
	ERROR
	FATAL


## JobServer
Permet d’avoir une sortie JSON des résultats obtenu de l’application
https://github.com/spark-jobserver/spark-jobserver
https://github.com/spark-jobserver

## Lien vers les jobs running
http://157.26.83.16:4040/jobs/

## Charts
Scala Charts : https://github.com/wookietreiber/scala-chart

http://gradientflow.com/2014/08/11/bits-from-the-data-store-3/
http://blog.andreamostosi.name/big-data/

# 28.05.2015
## 15:00
Correction de code permettant de sauvegarder uniquement les RDD possédant un correspondant (Evite les @ seul)

## 17:00
Correction de code, maintenant les tweets a destinataire multiple sont sauvegarder individuellement dans la base de données

## A voir plus tard:
- Il serait bien d’allouer plus de mémoire pour les jobs lors des prochains essaies : https://spark.apache.org/docs/latest/configuration.html
- Fréquence d’analyse des données: dépends du Nombre de réponse

# 27.05.2015

# Etude de Graphx

Quelques exemple sympathique sur le calcul de distance et analyse de communauté:


## Cours sur Graphx
**Très bien** http://ampcamp.berkeley.edu/big-data-mini-course/graph-analytics-with-graphx.html	

http://kukuruku.co/hub/algorithms/social-network-analysis-spark-graphx

**Très bien** https://databricks-training.s3.amazonaws.com/slides/graphx@sparksummit_2014-07.pdf 	

## Cours sur Spark
http://ampcamp.berkeley.edu/big-data-mini-course/realtime-processing-with-spark-streaming.html

## Triangles counting
http://in.bgu.ac.il/en/engn/ise/dmbi2014/Documents/Large-scale%20Machine%20Learning%20with%20GraphLab.pdf

# Algorithmes pour la détection de communauté

## Triangle-Counting
Inclus dans Graphx

## K-core Decomposition
https://github.com/ankurdave/spark/blob/vldb/graphx/src/main/scala/org/apache/spark/graphx/lib/KCoreFast.scala

## K-Truss

# Algorithmes analyse de graphes

## Calcul de distances
http://edutechwiki.unige.ch/fr/Clustering_et_classification_hi%C3%A9rarchique_en_text_mining

## Centralisé, degré, etc
http://fr.wikipedia.org/wiki/Analyse_des_r%C3%A9seaux_sociaux

## Segmenting Audience with KMeans and Voronoi Diagram using Spark and MLlib
https://chimpler.wordpress.com/2014/07/11/segmenting-audience-with-kmeans-and-voronoi-diagram-using-spark-and-mllib/

## Machine learning and Data Mining - Association Analysis with Python
http://aimotion.blogspot.ch/2013/01/machine-learning-and-data-mining.html

## Créer un graph a partir de RDD
// Assume the SparkContext has already been constructed
val sc: SparkContext
// Create an RDD for the vertices
val users: RDD[(VertexId, (String, String))] =
  sc.parallelize(Array((3L, ("rxin", "student")), (7L, ("jgonzal", "postdoc")),
                       (5L, ("franklin", "prof")), (2L, ("istoica", "prof"))))
// Create an RDD for edges
val relationships: RDD[Edge[String]] =
  sc.parallelize(Array(Edge(3L, 7L, "collab"),    Edge(5L, 3L, "advisor"),
                       Edge(2L, 5L, "colleague"), Edge(5L, 7L, "pi")))
// Define a default user in case there are relationship with missing user
val defaultUser = ("John Doe", "Missing")
// Build the initial Graph
val graph = Graph(users, relationships, defaultUser)



# 26.05.2015

## Description de l’algorithme

1. Accumulation des tweets possédant uniquement le symbole @
2. Lorsqu’un tweet est récupérer:
	2.1. Sauvegarder la communication entre deux personnes (Cassandra)
	2.2. Chaque utilisateur devient un NOEUD
	2.3. L’arret entre deux utilisateurs regroupes le nombre de communication bidirectionnel ainsi

Une communauté est définie :
- Par le nombre de messages entre utilisateurs
- Ratio de messages entre utilisateur
- Sujet de conversation (Le topic)

LE TOPIC
- Celui-ci peut évoluer selon un threshold entre le top 5 des mots du topic en comparaison avec le nouveau mot. Ainsi on regarde si le mot fait partie du sujet ou si il est sujet d’un nouveau topic.

A FAIRE :
- Planning
- Cahier des charges
- Programme de test graph
	- Ne pas oublier de cacher : Caching and Uncaching


Lien vers le devblog de databricks
https://databricks.com/blog/category/developer


Liens:
http://ampcamp.berkeley.edu/big-data-mini-course/graph-analytics-with-graphx.html
https://spark.apache.org/docs/latest/graphx-programming-guide.html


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