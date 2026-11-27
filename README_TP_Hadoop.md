# Compte rendu du TP Hadoop sous Ubuntu : clusters, HDFS, YARN, MapReduce et Python

**Étudiant :** BOKA ANGE  
**Formation :** Mathématiques-Informatique  
**Environnement :** Ubuntu sur machine virtuelle VirtualBox  
**Version de Hadoop :** 3.3.6

---

## PARTIE 1 — Présentation des clusters et de Hadoop

### Notions étudiées

Un **cluster** est un ensemble d'ordinateurs, appelés *nœuds*, reliés par un réseau et coordonnés pour travailler comme un seul système.

Les principaux avantages d'un cluster sont :
- **Le stockage distribué :** répartir de grandes quantités de données sur plusieurs machines.
- **Le traitement parallèle :** répartir les calculs entre plusieurs nœuds.
- **La tolérance aux pannes :** continuer certaines opérations lorsqu'un nœud tombe en panne, si le cluster est configuré avec les mécanismes de réplication et de reprise nécessaires.

### Scalabilité verticale et horizontale

- **Scalabilité verticale (scale-up) :** augmenter les ressources d'une machine existante, par exemple sa mémoire vive, son processeur ou son stockage.
- **Scalabilité horizontale (scale-out) :** ajouter de nouvelles machines au cluster.

Hadoop exploite principalement la **scalabilité horizontale** : il est possible d'ajouter des nœuds pour augmenter les capacités de stockage et de traitement.

### Présentation d'Apache Hadoop

Apache Hadoop est un framework open source permettant de stocker et de traiter de grands volumes de données sur plusieurs machines.

Ses principaux composants sont :

| Composant | Rôle |
|---|---|
| HDFS | Système de fichiers distribué qui stocke les données en blocs. |
| YARN | Gestionnaire des ressources et des applications du cluster. |
| MapReduce | Modèle de programmation permettant de traiter les données en parallèle. |

### HDFS : principaux composants

- **NameNode :** gère les métadonnées de HDFS, notamment les noms des fichiers, les blocs et leur emplacement.
- **DataNode :** stocke les blocs de données.
- **Secondary NameNode :** réalise périodiquement des points de contrôle des métadonnées. Ce n'est pas une copie de secours du NameNode.

### YARN : principaux composants

- **ResourceManager :** gère les ressources disponibles dans le cluster.
- **NodeManager :** gère les ressources et les conteneurs sur un nœud.
- **ApplicationMaster :** négocie les ressources nécessaires à une application et coordonne l'exécution de ses tâches.

### Modes de déploiement

| Mode | Description |
|---|---|
| Local (standalone) | Exécution locale sans HDFS ni démons distribués. |
| Pseudo-distribué | Tous les démons Hadoop fonctionnent sur une seule machine. |
| Totalement distribué | Les démons sont répartis sur plusieurs machines. |

**Mode utilisé dans ce TP :** pseudo-distribué.

### Réponses aux questions de cette partie

**Question 1 : Qu'est-ce qu'un cluster et quels sont ses avantages ?**

Un cluster est un ensemble d'ordinateurs reliés par un réseau et qui travaillent ensemble comme un seul système. Il permet de stocker de grandes quantités de données, de traiter les données en parallèle et d'améliorer la disponibilité du service en cas de panne, lorsque le cluster est correctement configuré.

**Question 2 : Quelle différence entre la scalabilité verticale et horizontale ? Laquelle Hadoop exploite-t-il ?**

La scalabilité verticale consiste à augmenter les ressources d'une machine. La scalabilité horizontale consiste à ajouter des machines. Hadoop exploite principalement la scalabilité horizontale.

**Question 3 : Quel est le rôle du NameNode ?**

Le NameNode gère les métadonnées de HDFS : l'arborescence des fichiers, les informations sur les blocs et leur emplacement dans les DataNodes. Il ne stocke pas directement le contenu des fichiers.

**Question 4 : Le Secondary NameNode est-il une copie de secours du NameNode ?**

Non. Il fusionne périodiquement l'image du système de fichiers (`fsimage`) et le journal des modifications (`edits`) pour créer des points de contrôle. Il ne remplace pas automatiquement le NameNode en cas de panne.

---

## PARTIE 2 — Installation et configuration de Hadoop en mode pseudo-distribué

### 2.1 Mise à jour du système et installation de Java

**Commandes exécutées dans le terminal Ubuntu**

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y openjdk-11-jdk ssh pdsh wget python3
java -version
```

**Rôle des commandes**
- `apt update` actualise la liste des paquets disponibles.
- `apt upgrade -y` installe les mises à jour.
- `apt install` installe Java, SSH, pdsh, wget et Python 3.
- `java -version` vérifie la version de Java installée.

**Résultat obtenu :** OpenJDK 11.0.33.

### 2.2 Création d'un utilisateur dédié

```bash
sudo adduser hadoop
sudo usermod -aG sudo hadoop
su - hadoop
```

**Rôle :** créer un compte dédié à l'exécution de Hadoop et ouvrir une session avec cet utilisateur.

**Résultat observé :** l'invite du terminal devient `hadoop@hadoop-tp:~$`.

### 2.3 Configuration de SSH sans mot de passe

```bash
ssh-keygen -t rsa -P '' -f ~/.ssh/id_rsa
cat ~/.ssh/id_rsa.pub >> ~/.ssh/authorized_keys
chmod 0600 ~/.ssh/authorized_keys
ssh localhost
exit
```

**Rôle :**
- Générer une paire de clés SSH.
- Ajouter la clé publique à la liste des clés autorisées.
- Protéger le fichier `authorized_keys`.
- Vérifier que l'utilisateur Hadoop peut se connecter à `localhost` sans saisir de mot de passe.

**Pourquoi SSH ?** Les scripts de démarrage Hadoop utilisent SSH pour lancer les différents démons, même lorsque tous les composants se trouvent sur la même machine.

### 2.4 Téléchargement et installation de Hadoop

```bash
cd ~
wget https://archive.apache.org/dist/hadoop/common/hadoop-3.3.6/hadoop-3.3.6.tar.gz
tar -xzf hadoop-3.3.6.tar.gz
mv hadoop-3.3.6 hadoop
```

**Rôle :**
- `wget` télécharge l'archive Hadoop 3.3.6.
- `tar -xzf` extrait l'archive compressée.
- `mv` renomme le dossier extrait en `hadoop`.

**Résultat obtenu :** Hadoop 3.3.6 est installé dans le dossier `/home/hadoop/hadoop`.

### 2.5 Configuration des variables d'environnement

Le bloc suivant a été ajouté à la fin du fichier `~/.bashrc` :

```bash
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-amd64
export HADOOP_HOME=$HOME/hadoop
export HADOOP_CONF_DIR=$HADOOP_HOME/etc/hadoop
export HADOOP_MAPRED_HOME=$HADOOP_HOME
export HADOOP_COMMON_HOME=$HADOOP_HOME
export HADOOP_HDFS_HOME=$HADOOP_HOME
export HADOOP_YARN_HOME=$HADOOP_HOME
export PDSH_RCMD_TYPE=ssh
export PATH=$PATH:$HADOOP_HOME/bin:$HADOOP_HOME/sbin
```

Puis les commandes suivantes ont été exécutées :

```bash
source ~/.bashrc
hadoop version
```

**Résultat obtenu :** Hadoop 3.3.6.

**Rôle des variables :**
- `JAVA_HOME` indique où Java est installé.
- `HADOOP_HOME` indique le dossier d'installation de Hadoop.
- `HADOOP_CONF_DIR` indique le dossier de configuration.
- Les variables `HADOOP_*_HOME` précisent les emplacements des composants Hadoop.
- `PATH` permet d'exécuter les commandes Hadoop depuis différents dossiers.
- `PDSH_RCMD_TYPE=ssh` demande à pdsh d'utiliser SSH.

### 2.6 Configuration des fichiers Hadoop

Les fichiers de configuration utilisés sont les suivants :

| Fichier | Rôle | Paramètre principal |
|---|---|---|
| `hadoop-env.sh` | Définir l'environnement Java de Hadoop | `JAVA_HOME` |
| `core-site.xml` | Définir le système de fichiers par défaut | `fs.defaultFS = hdfs://localhost:9000` |
| `hdfs-site.xml` | Configurer HDFS | `dfs.replication = 1` |
| `mapred-site.xml` | Configurer MapReduce | `mapreduce.framework.name = yarn` |
| `yarn-site.xml` | Configurer YARN | service de shuffle et paramètres mémoire |

**Point important :** le facteur de réplication est fixé à `1`, car le cluster du TP ne comporte qu'un seul DataNode.

**Erreur rencontrée et corrigée :** une balise `<configuration>` en double avait été introduite dans `yarn-site.xml`. Une balise ouvrante en trop a été supprimée afin de rendre le fichier XML valide.

### 2.7 Création des dossiers, formatage de HDFS et démarrage

```bash
mkdir -p ~/hadoopdata/{namenode,datanode,tmp}
hdfs namenode -format
start-dfs.sh
start-yarn.sh
jps
```

**Rôle :**
- Créer les dossiers de stockage des métadonnées et des blocs.
- Initialiser le NameNode avec `hdfs namenode -format`.
- Démarrer HDFS avec `start-dfs.sh`.
- Démarrer YARN avec `start-yarn.sh`.
- Vérifier les processus Java avec `jps`.

**Résultat obtenu au formatage :**

```text
Storage directory /home/hadoop/hadoopdata/namenode has been successfully formatted.
```

**Résultat obtenu au démarrage :**

```text
Starting namenodes on [localhost]
Starting datanodes
Starting secondary namenodes [hadoop-tp]
Starting resourcemanager
Starting nodemanagers
```

**Attention :** le formatage du NameNode ne doit pas être répété sur un cluster déjà utilisé. Il réinitialise les métadonnées de HDFS.

### 2.8 Vérification des services et interfaces web

**Commande exécutée :**

```bash
jps
```

**Processus observés :**

```text
NodeManager
ResourceManager
SecondaryNameNode
DataNode
NameNode
Jps
```

| Processus | Rôle |
|---|---|
| NameNode | Gérer les métadonnées HDFS |
| DataNode | Stocker les blocs |
| SecondaryNameNode | Créer des points de contrôle |
| ResourceManager | Gérer les ressources YARN |
| NodeManager | Gérer les ressources du nœud |

Les interfaces web utilisées sont :
- **NameNode / HDFS :** port `9870`.
- **ResourceManager / YARN :** port `8088`.

La VM étant en réseau NAT, les interfaces ont été consultées à travers un tunnel SSH.

### Réponses aux questions de cette partie

**Question 1 : Pourquoi installer Java avant Hadoop ?**

Hadoop est développé en Java. Il a donc besoin d'un environnement Java pour exécuter ses composants.

**Question 2 : Pourquoi créer un utilisateur dédié nommé `hadoop` ?**

Cela permet d'isoler les fichiers, les configurations et les processus Hadoop du compte utilisateur principal.

**Question 3 : Pourquoi configurer SSH sans mot de passe ?**

Les scripts Hadoop utilisent SSH pour démarrer les démons sur les différents nœuds. L'authentification par clé permet ces connexions sans intervention manuelle.

**Question 4 : À quoi servent les variables `JAVA_HOME` et `HADOOP_HOME` ?**

`JAVA_HOME` indique le dossier d'installation de Java. `HADOOP_HOME` indique le dossier d'installation de Hadoop.

**Question 5 : Pourquoi définir `dfs.replication = 1` dans ce TP ?**

Parce que le cluster pseudo-distribué ne possède qu'un seul DataNode. Il ne peut donc pas conserver plusieurs copies d'un même bloc sur des nœuds différents.

---

## PARTIE 3 — Manipulation du système de fichiers HDFS

### Exercice 1 — Premiers pas avec HDFS

**Objectif :** créer un dossier dans HDFS, envoyer un fichier local, consulter son contenu et vérifier ses blocs.

### Commandes exécutées dans le terminal Ubuntu

```bash
hdfs dfs -mkdir -p /user/hadoop/tp/input
mkdir -p ~/tp
cd ~/tp

cat > poeme.txt << 'EOF'
le chat dort sur le tapis
le chien court dans le jardin
le chat court apres le chien
EOF

hdfs dfs -put poeme.txt /user/hadoop/tp/input/
hdfs dfs -ls /user/hadoop/tp/input
hdfs dfs -cat /user/hadoop/tp/input/poeme.txt
hdfs fsck /user/hadoop/tp/input/poeme.txt -files -blocks -locations
```

**Rôle des commandes**

| Commande | Rôle |
|---|---|
| `hdfs dfs -mkdir -p` | Créer un dossier dans HDFS |
| `hdfs dfs -put` | Copier un fichier local vers HDFS |
| `hdfs dfs -ls` | Lister les fichiers et dossiers HDFS |
| `hdfs dfs -cat` | Afficher le contenu d'un fichier HDFS |
| `hdfs fsck` | Vérifier l'état du fichier et ses blocs |

### Résultats obtenus

```text
Found 1 items
-rw-r--r--   1 hadoop supergroup 85 ... /user/hadoop/tp/input/poeme.txt
```

Vérification des blocs :

```text
/user/hadoop/tp/input/poeme.txt 85 bytes, replicated: replication=1, 1 block(s): OK
Status: HEALTHY
```

**Interprétation :** le fichier fait 85 octets et occupe un seul bloc. La taille de bloc configurée est de 128 Mo, mais HDFS ne réserve pas 128 Mo pour un fichier de 85 octets.

### Réponses aux questions

**Question 1 : Combien de blocs le fichier `poeme.txt` occupe-t-il ? Pourquoi ?**

Il occupe un seul bloc, car sa taille de 85 octets est inférieure à la taille maximale d'un bloc HDFS, fixée à 128 Mo.

**Question 2 : Comment retrouver le fichier dans l'interface web du NameNode ?**

Ouvrir l'interface du NameNode sur le port `9870`, puis parcourir le système de fichiers jusqu'à `/user/hadoop/tp/input/poeme.txt`.

**Question 3 : Combien de blocs faut-il pour stocker un fichier de 1 Go avec une taille de bloc de 128 Mo ? Quel espace est utilisé avec une réplication de 3 ?**

En utilisant la convention du sujet, 1 Go = 1024 Mo :

- Nombre de blocs : 1024 / 128 = **8 blocs**.
- Avec une réplication de 3 : 8 × 3 = **24 copies de blocs**.
- Espace total théorique : 24 × 128 Mo = **3072 Mo, soit 3 Go**.

---

## PARTIE 4 — Le modèle de programmation MapReduce

### 4.1 Principe

MapReduce est un modèle de programmation qui permet de traiter de grandes quantités de données en répartissant le travail entre plusieurs tâches.

Le traitement repose principalement sur deux fonctions :
- **Map :** lit les données et produit des paires clé-valeur.
- **Reduce :** regroupe et agrège les valeurs associées à une même clé.

### 4.2 Phases d'un job MapReduce

1. **Input / InputSplit :** Hadoop découpe logiquement les données d'entrée.
2. **Map :** le Mapper transforme les données en paires clé-valeur.
3. **Combiner (facultatif) :** effectue une agrégation locale des résultats Map lorsque cela est possible.
4. **Partitionnement :** détermine le Reducer qui recevra chaque clé.
5. **Shuffle et Sort :** transfère, regroupe et trie les données par clé.
6. **Reduce :** agrège les valeurs de chaque clé.
7. **Output :** écrit les résultats dans HDFS.

Le développeur écrit principalement le Mapper et le Reducer. Le Combiner est facultatif. Hadoop prend en charge les autres phases.

### 4.3 Exemple : WordCount

Pour l'entrée :

```text
chat chien chat
```

Le Mapper produit :

```text
chat    1
chien   1
chat    1
```

Après Shuffle et Sort :

```text
chat    [1, 1]
chien   [1]
```

Le Reducer additionne les valeurs :

```text
chat    2
chien   1
```

### Réponses aux questions

**Question 1 : Pourquoi les lignes d'une même clé arrivent-elles consécutivement au Reducer ?**

Parce que Hadoop exécute les phases Shuffle et Sort avant le Reducer. Les données sont regroupées et triées par clé.

**Question 2 : Quel est le rôle du Combiner ?**

Le Combiner effectue une agrégation locale des résultats du Mapper afin de réduire la quantité de données transférées vers les Reducers.

**Question 3 : Pourquoi le Combiner ne peut-il pas calculer directement une moyenne ?**

La moyenne des moyennes partielles n'est pas nécessairement égale à la moyenne générale. Il faut transmettre la somme et le nombre d'éléments, puis calculer la moyenne finale avec ces deux informations.

---

## PARTIE 5 — Programmation MapReduce en Python avec Hadoop Streaming

### Principe commun

Hadoop Streaming permet d'utiliser des programmes Python comme Mapper et Reducer.

- Le Mapper lit les données depuis l'entrée standard (`stdin`).
- Il écrit des paires `clé<TAB>valeur` sur la sortie standard (`stdout`).
- Hadoop regroupe et trie les clés.
- Le Reducer traite les valeurs associées à chaque clé.
- Les résultats sont enregistrés dans HDFS.

Les tests locaux ont été effectués avec le principe :

```bash
cat fichier_entree | python3 mapper.py | sort | python3 reducer.py
```

### Exercice 2 — WordCount sur le fichier `miserables.txt`

**Objectif :** compter le nombre d'occurrences de chaque mot dans un texte.

**Fichier d'entrée :** `miserables.txt`, téléchargé depuis Project Gutenberg.

**Programmes utilisés :**
- `mapper.py`
- `reducer.py`

**Commande de téléchargement exécutée :**

```bash
wget -O ~/tp/miserables.txt https://dev.gutenberg.org/cache/epub/17489/pg17489.txt
```

**Principe du Mapper :** extraire les mots du texte et émettre `mot<TAB>1`.

**Principe du Reducer :** additionner les occurrences de chaque mot.

**Exécution Hadoop Streaming :**

```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.3.6.jar \
-files mapper.py,reducer.py \
-mapper "python3 mapper.py" \
-reducer "python3 reducer.py" \
-input /user/hadoop/tp/livre \
-output /user/hadoop/tp/output_wordcount
```

**Résultat :** le job WordCount a été exécuté avec succès sur Hadoop. Le résultat a compté **12 594 mots distincts**.

**À retenir :** WordCount est l'exemple classique de MapReduce : le Mapper émet un compteur de 1 pour chaque mot et le Reducer additionne les compteurs.

### Exercice 3 — Chiffre d'affaires par ville

**Objectif :** calculer le chiffre d'affaires total et le nombre de ventes par ville.

**Fichier d'entrée :** `ventes.csv`.

**Programmes utilisés :**
- `mapper_ventes.py`
- `reducer_ventes.py`

**Principe du Mapper :** calculer le montant de chaque vente (`quantité × prix_unitaire`) et émettre la ville comme clé.

**Principe du Reducer :** additionner les montants et compter les ventes pour chaque ville.

**Exécution Hadoop Streaming :**

```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.3.6.jar \
-files mapper_ventes.py,reducer_ventes.py \
-mapper "python3 mapper_ventes.py" \
-reducer "python3 reducer_ventes.py" \
-input /user/hadoop/tp/ventes \
-output /user/hadoop/tp/output_ventes
```

**Résultat obtenu :**

```text
Abidjan       910000  3
Bouake        445000  2
Korhogo        40000  1
San-Pedro     260000  2
Yamoussoukro  540000  2
```

Le job a été exécuté avec succès : `job_1795782787022_0004`.

### Exercice 4 — Température maximale par année

**Objectif :** déterminer la température maximale enregistrée pour chaque année.

**Fichier d'entrée :** `meteo.txt`.

**Contenu du fichier :**

```text
2024,ABJ,31.2
2024,BKE,33.5
2025,ABJ,32.8
2025,KHG,36.1
2024,KHG,35.0
2025,BKE,30.9
```

**Programmes utilisés :**
- `mapper_meteo.py`
- `reducer_meteo.py`

**Principe du Mapper :** émettre l'année comme clé et la température comme valeur.

**Principe du Reducer :** conserver la température maximale pour chaque année.

**Exécution Hadoop Streaming :**

```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.3.6.jar \
-files mapper_meteo.py,reducer_meteo.py \
-mapper "python3 mapper_meteo.py" \
-reducer "python3 reducer_meteo.py" \
-input /user/hadoop/tp/meteo \
-output /user/hadoop/tp/output_meteo
```

**Résultat obtenu :**

```text
2024    35.0
2025    36.1
```

Le job a été exécuté avec succès : `job_1795782787022_0005`.

### Exercice 5 — Moyenne des notes par matière avec Combiner

**Objectif :** calculer la moyenne des notes pour chaque matière.

**Fichier d'entrée :** `notes.csv`.

**Programmes utilisés :**
- `mapper_notes.py`
- `combiner_notes.py`
- `reducer_notes.py`

**Principe du Mapper :** émettre la matière, la note et le compteur `1`.

**Principe du Combiner :** calculer des sommes et des nombres partiels pour chaque matière.

**Principe du Reducer :** additionner les sommes et les nombres, puis calculer la moyenne finale.

**Exécution Hadoop Streaming :**

```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.3.6.jar \
-files mapper_notes.py,combiner_notes.py,reducer_notes.py \
-mapper "python3 mapper_notes.py" \
-combiner "python3 combiner_notes.py" \
-reducer "python3 reducer_notes.py" \
-input /user/hadoop/tp/notes \
-output /user/hadoop/tp/output_notes
```

**Résultat obtenu :**

```text
Informatique    13.33
Mathematiques   15.00
```

Le job a été exécuté avec succès.

**Pourquoi le Combiner ne calcule-t-il pas directement la moyenne ?**

Parce que la moyenne des moyennes partielles peut produire un résultat incorrect lorsque les groupes n'ont pas le même nombre de notes. Le Combiner transmet donc une somme et un nombre. Le Reducer calcule ensuite `somme / nombre`.

**Précision :** le fichier de notes utilisé est un jeu de données de test constitué pour l'exercice.

### Exercice 6 — Index inversé

**Objectif :** associer chaque mot aux fichiers dans lesquels il apparaît.

**Fichiers d'entrée :**
- `textes/fichier1.txt`
- `textes/fichier2.txt`

**Programmes utilisés :**
- `mapper_index.py`
- `reducer_index.py`

**Principe du Mapper :** émettre chaque mot comme clé et le nom du fichier comme valeur. Le nom du fichier est récupéré grâce à la variable d'environnement fournie par Hadoop Streaming.

**Principe du Reducer :** regrouper les noms de fichiers associés à chaque mot.

**Exécution Hadoop Streaming :**

```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.3.6.jar \
-files mapper_index.py,reducer_index.py \
-mapper "python3 mapper_index.py" \
-reducer "python3 reducer_index.py" \
-input /user/hadoop/tp/index \
-output /user/hadoop/tp/output_index
```

**Résultat obtenu :**

```text
analyse      fichier2.txt
de           fichier1.txt
distribuées  fichier2.txt
données      fichier1.txt, fichier2.txt
hadoop       fichier1.txt, fichier2.txt
les          fichier1.txt, fichier2.txt
permet       fichier1.txt
programmer   fichier1.txt
python       fichier1.txt, fichier2.txt
sont         fichier2.txt
stocke       fichier2.txt
traite       fichier1.txt
utilise      fichier1.txt
```

Le job a été exécuté avec succès.

**À retenir :** l'index inversé permet de retrouver les documents contenant un mot donné.

### Section 5.5 — Exécution avec plusieurs Reducers

**Objectif :** exécuter WordCount avec trois Reducers au lieu d'un seul.

**Commande exécutée :**

```bash
hadoop jar $HADOOP_HOME/share/hadoop/tools/lib/hadoop-streaming-3.3.6.jar \
-D mapreduce.job.reduces=3 \
-files mapper.py,reducer.py \
-mapper "python3 mapper.py" \
-reducer "python3 reducer.py" \
-input /user/hadoop/tp/livre \
-output /user/hadoop/tp/output_3red
```

**Vérification des fichiers de sortie :**

```bash
hdfs dfs -ls /user/hadoop/tp/output_3red
```

**Résultat obtenu :**

```text
_SUCCESS
part-00000
part-00001
part-00002
```

Les trois fichiers de sortie ont été créés. Les premières lignes observées étaient :

```text
=== part-00000 ===
abaissait       2
abandonna       1
abdique         1
abnégation     3
aboie           1

=== part-00001 ===
abaissement     1
abaissé         1
abandon         3
abandonne       1
abandonnons     1

=== part-00002 ===
a               636
abaissaient     1
abandonnée      1
abbaye          1
abbé            14
```

Le job a terminé avec le statut `SUCCEEDED`. Un message de connexion au serveur d'historique est apparu dans le terminal après la fin du job, mais les fichiers de sortie et le fichier `_SUCCESS` étaient présents.

**Interprétation :** Hadoop a réparti les clés entre trois Reducers. Chaque mot est traité par un seul Reducer et apparaît donc dans un seul fichier `part-*`.

---

## PARTIE 6 — Dépannage, limites et passage à un cluster multi-nœuds

### 6.1 Problèmes fréquents et solutions

| Problème | Cause possible | Solution indiquée dans le TP |
|---|---|---|
| `JAVA_HOME is not set` | Variable Java absente ou incorrecte | Définir `JAVA_HOME` dans `hadoop-env.sh`. |
| `SSH publickey` au démarrage | Authentification SSH non configurée | Vérifier la clé publique et tester `ssh localhost`. |
| `pdsh ... Connection refused` | pdsh utilise rsh au lieu de SSH | Définir `PDSH_RCMD_TYPE=ssh`. |
| DataNode absent de `jps` | Identifiant de cluster différent après reformatage du NameNode | Vérifier les dossiers de données et le `clusterID`. |
| Erreur de classe MRAppMaster | Variables Hadoop non transmises à YARN | Vérifier les propriétés d'environnement dans `mapred-site.xml`. |
| `subprocess failed with code 1` | Erreur dans le Mapper ou le Reducer Python | Tester les scripts localement avec `cat`, `sort` et consulter les logs YARN. |
| `Output directory already exists` | Le dossier de sortie existe déjà dans HDFS | Supprimer le dossier de sortie avant de relancer le job. |
| NameNode en safe mode | HDFS est temporairement en mode sans écriture | Attendre la sortie automatique du mode ou vérifier son état. |

**Exemple pour supprimer un ancien dossier de sortie :**

```bash
hdfs dfs -rm -r /user/hadoop/tp/output_wordcount
```

Cette commande doit être utilisée uniquement si l'on souhaite réellement supprimer ce résultat pour relancer le job.

### 6.2 Passage à un vrai cluster multi-nœuds

Dans un cluster totalement distribué, les services Hadoop sont répartis sur plusieurs machines.

Les principales étapes sont :

1. Installer Java, SSH et la même version de Hadoop sur chaque machine.
2. Configurer la résolution des noms des machines avec `/etc/hosts` ou un DNS.
3. Configurer l'authentification SSH entre le nœud maître et les nœuds de travail.
4. Configurer `core-site.xml` avec le nom du maître au lieu de `localhost`.
5. Configurer `yarn-site.xml` avec le nom d'hôte du ResourceManager.
6. Définir le facteur de réplication HDFS, généralement 2 ou 3 selon l'infrastructure.
7. Déclarer les nœuds de travail dans le fichier `workers`.
8. Copier la configuration sur les machines.
9. Formater le NameNode lors de l'initialisation du cluster, puis démarrer HDFS et YARN.

La commande suivante permet de vérifier l'état des DataNodes :

```bash
hdfs dfsadmin -report
```

**Remarque :** le TP a été réalisé en mode pseudo-distribué sur une seule machine. Le déploiement réel sur plusieurs machines est présenté ici comme une notion de cours et n'a pas été réalisé dans cet environnement.

### Questions de synthèse

**Question 1 : Donnez une définition d'un cluster et citez trois avantages.**

Un cluster est un ensemble d'ordinateurs reliés par un réseau et qui travaillent ensemble comme un seul système. Il permet de stocker de grandes quantités de données, de traiter les données en parallèle et d'améliorer la disponibilité du service lorsque plusieurs nœuds sont disponibles.

**Question 2 : Quelle différence entre scalabilité verticale et horizontale ? Laquelle Hadoop exploite-t-il ?**

La scalabilité verticale consiste à augmenter les ressources d'une machine. La scalabilité horizontale consiste à ajouter des machines. Hadoop exploite principalement la scalabilité horizontale.

**Question 3 : Quel est le rôle du NameNode ? Pourquoi constitue-t-il un point sensible ?**

Le NameNode gère les métadonnées de HDFS, notamment les noms des fichiers et l'emplacement des blocs. Il est sensible parce que les opérations sur HDFS dépendent de ces métadonnées. Dans une configuration simple sans haute disponibilité, sa panne peut rendre le système de fichiers inaccessible.

**Question 4 : Le Secondary NameNode est-il une copie de secours du NameNode ?**

Non. Il crée des points de contrôle en fusionnant `fsimage` et `edits`. Il ne remplace pas automatiquement le NameNode en cas de panne.

**Question 5 : Qu'est-ce que la localité des données et pourquoi est-elle importante ?**

La localité des données consiste à exécuter le traitement au plus près des données stockées. Elle réduit les transferts sur le réseau et améliore les performances.

**Question 6 : Décrivez les phases d'un job MapReduce et indiquez celles écrites par le développeur.**

Les phases sont : Input/Split, Map, Combiner (facultatif), Partition, Shuffle & Sort, Reduce et Output. Le développeur écrit principalement le Mapper et le Reducer, et éventuellement le Combiner.

**Question 7 : Pourquoi le Reducer Python peut-il supposer que les lignes d'une même clé sont consécutives ?**

Parce que Hadoop trie et regroupe les données par clé pendant les phases Shuffle et Sort avant de les transmettre au Reducer.

**Question 8 : Dans quels cas un Combiner est-il utilisable ? Donnez un exemple où il ne l'est pas directement.**

Un Combiner est adapté aux opérations qui peuvent être agrégées localement sans changer le résultat final, comme la somme, le minimum ou le maximum. Il ne faut pas calculer directement une moyenne partielle puis faire la moyenne de ces moyennes. Pour une moyenne, il faut transmettre la somme et le nombre d'éléments.

**Question 9 : Que se passe-t-il si un nœud tombe en panne pendant l'exécution d'une tâche Map ?**

YARN détecte l'échec de la tâche et peut la relancer sur un autre nœud. HDFS peut fournir une autre copie du bloc si la réplication est configurée et si un autre nœud est disponible. Dans notre cluster pseudo-distribué à un seul nœud, cette tolérance aux pannes n'a pas pu être démontrée.

**Question 10 : Citez deux limites de MapReduce et un outil de l'écosystème qui y répond.**

MapReduce peut être lent pour les traitements itératifs, car les résultats intermédiaires sont souvent écrits sur disque. Il est également peu adapté aux traitements interactifs à faible latence. Apache Spark répond notamment à ces limites grâce à ses traitements en mémoire.

---

## Conclusion

Ce TP a permis de découvrir l'architecture Hadoop et de mettre en pratique ses principaux composants. L'installation pseudo-distribuée a permis de démarrer HDFS et YARN, de manipuler les fichiers dans HDFS et de suivre l'exécution des applications.

Les exercices MapReduce ont permis de mettre en œuvre plusieurs traitements en Python : comptage de mots, calcul du chiffre d'affaires par ville, recherche de températures maximales, calcul de moyennes avec Combiner, création d'un index inversé et exécution avec plusieurs Reducers.

Le TP a également permis de comprendre l'intérêt du stockage distribué, du traitement parallèle, de la localité des données et de la répartition des tâches.

