![Eclipse](https://eclipse.org/eclipse.org-common/themes/solstice/public/images/logo/eclipse-800x188.png)
Pour réaliser le développement nécessaire au projet, nous avons choisi d'utiliser [Eclipse IDE for Java EE Developers](https://eclipse.org/downloads/). L'ensemble du code est quant à lui stocké sur un serveur SVN.

***

# Les projets
## prov

Ce projet est codé en JAVA et utilise MAVEN pour gérer les dépendances.

## ihmjava

Ce projet est codé en JAVA et HTML5 et utilise MAVEN pour gérer les dépendances.

# Eclipse et SVN

[Configuration du dépôt SVN dans eclipse.](https://eclipse.org/subversive/documentation/teamSupport/new_location_wiz.php)

# Eclipse et MAVEN

Pour convertir un projet en projet maven, procédez comme sur l'image suivante.
![Convert to maven](http://www.codingpedia.org/wp-content/uploads/2013/08/8-convert-maven-project.png)

# Eclipse Maven + Dynamic Web Project

Pour configurer le projet ihmjava, il faut :  
1. récupérer le projet depuis le SVN en tant que Dynamic Web Project et changer le _default output folder_ par `target\classes`.   
2. modifier les propriétés du projet et supprimer le dossier WebContent. Voir images ci-après. [Image : src folder.](https://drive.google.com/file/d/0B0Ct-G0yifWtNmpTRTYxazAtX0E/view?usp=sharing), [Image : projet's facet.](https://drive.google.com/file/d/0B0Ct-G0yifWtT1d4TzNaRlB5am8/view?usp=sharing), [Image : delete WebContent.](https://drive.google.com/file/d/0B0Ct-G0yifWtelZNRmd0Zmc2Zjg/view?usp=sharing)   
3. convertir le projet en projet MAVEN (voir procédure ci-dessus) et faire une mise à jour du projet. [Image : update project.](https://drive.google.com/file/d/0B0Ct-G0yifWtelZNRmd0Zmc2Zjg/view?usp=sharing)  
4. vérifier que le dossier webapp est toujours selectionné comme dossier source (image src folder ci-dessus)  
5. faire ctrl + shift + r dans eclipse, rechercher "org.eclipse.wst.common.component" et modifier toutes les occurences de _WebContent_ par _src/main/webapp_.  
6. enfin, lancer la commande eclipse:eclipse afin de mettre à jour les paramètres de votre projet dans eclipse  
  