# Guide administrateur
## Prov : Les classes Main disponibles
### ChargeMain

Ce main permet de générer des messages dans une file d'attente, de réaliser un traitement et de poster le résultat dans une nouvelle file d'attente. Le nom des deux files d'attente, le nombre de messages à envoyer, la latence dans le traitement des messages ainsi que le mode desktop, sont configurés dans le fichier de propriétés à l'intérieur du jar.  
Le _mode desktop_ permet d'afficher (ou non) les messages issues des mains de charge et de monitoring, soit dans la console d’exécution, soit dans une fenêtre graphique.  
**Remarque** : Le main de charge doit être exécuté avec le main de monitoring.  
**Remarque 2** : N'oubliez pas de purger la queue Mail -> [interface de gestion RabbitMQ](https://drive.google.com/file/d/0B0Ct-G0yifWtUkt5QjUxR01CeDQ/view?usp=sharing), [purge de la queue choisie](https://drive.google.com/file/d/0B0Ct-G0yifWteldrM0VOUzZPakU/view?usp=sharing).  

### MonitoringMain

Ce main permet de monitorer une queue, dont le nom est passé en paramètre (facultatif). Par défaut, la queue monitorée est celle configurée dans le fichier de propriétés (queueTraitement). Pour que les recommandations de l'application de monitoring soient les plus justes, trois paramètres sont à ajuster en fonction (notamment) de la puissance des machines, du temps de déploiement d'un nouveau serveur ...  
La _limite haute_ permet de définir le nombre de messages maximal au dessus duquel un point de relevé déclenchera une création d'instance.  
La _limite basse_ permet de définir le nombre de messages minimal en dessous duquel un point de relevé déclenchera la destruction d'une instance.  
Le _cooldown_ permet de définir le temps, en secondes, entre deux relevés de monitoring. Ceci permet d'éviter un effet "Yoyo" trop prononcé de création/destruction d'instances.  
**Remarque** : Il n'est pas possible de monitorer une queue qui n'existe pas.  
**Remarque 2** : La taille d'une queue est égale au nombre de messages non distribués (ready), plus (+), au nombre de messages non acquittés (unack).

[Schéma de fonctionnement du monitoring.](https://drive.google.com/file/d/0B0Ct-G0yifWtMF9rMDRyekkzZVU/view?usp=sharing)

### TraitementMain

Ce main permet de traiter les messages envoyés par l'interface utilisateur et de poster le résultat dans la queue qui sera écoutée par l'application d’envoi de mails.  
Le nom de la queue de traitement est dans le fichier de propriétés (_queueTraitement_).


### MailMain

Ce main permet de traiter les messages envoyés par l'application de traitement pour envoyer un mail à l'utilisateur.  
Le nom de la queue de traitement est dans le fichier de propriétés (_queueMail_).

## Exécuter les classes dans le JAR

### ChargeMain
java -cp JAR-AVEC-DÉPENDANCES.jar com.itescia.cloud.provisionning.ChargeMain

### MonitoringMain
java -cp JAR-AVEC-DÉPENDANCES.jar com.itescia.cloud.provisionning.MonitoringMain [NomQueue]

### TraitementMain
java -cp JAR-AVEC-DÉPENDANCES.jar com.itescia.cloud.provisionning.TraitementMain

### MailMain
java -cp JAR-AVEC-DÉPENDANCES.jar com.itescia.cloud.provisionning.MailMain

## Exécuter le WAR

1. Lancer dans un premier temps Tomcat (dans le cas d'un Tomcat installé, voir [cette procédure](https://drive.google.com/file/d/0B0Ct-G0yifWtdWQ0NHVVSVZJaGs/view?usp=sharing), ou rendez-vous dans le dossier de TOMCAT, dans le cas d'une version portable, et exécutez [startup.bat](https://drive.google.com/file/d/0B0Ct-G0yifWtN2x1LVZWSTVUaWs/view?usp=sharing)).  
2. Se rendre ensuite dans le dossier où est installé Tomcat et copier le fichier .war dans le [dossier webapp](https://drive.google.com/file/d/0B0Ct-G0yifWtc2QwQ1JlaTRqT28/view?usp=sharing).  
3. Enfin, aller dans votre navigateur et taper [http://localhost:8080/LE_NOM_DU_WAR](https://drive.google.com/file/d/0B0Ct-G0yifWtay13VkdCZGFGSUk/view?usp=sharing).  

## Le fichier de propriétés

### Les paramètres utiles, non décrit précédemment

Les paramètres concernant le serveur RabbitMQ sont :  
- _rmqServer_ : IP ou fqdn du serveur RabbitMQ  
- _id_ : nom d'un utilisateur RabbitMQ  
- _pass_ : mot de passe de cet utilisateur  
- _qos_ : permet de ne distribuer qu'au maximum x (le chiffre configuré) messages à la fois, par consommateur.

Les paramètres concernant les logs :  
- _`LOG_HOME`_ : est le chemin où les logs seront stockés,  
- _`LOG_LEVEL`_ : est le niveau de log souhaité.  

### Comment modifier les propriétés

Le fichier des propriétés se trouve à la racine de votre JAR et se nomme **config.properties**. Un JAR est en fait une archive ZIP, vous pouvez donc :  
- extraire le fichier,  
- modifier les paramètres qui y sont inclus,  
- ajouter votre nouvelle version du fichier au JAR.  