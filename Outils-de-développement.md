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
1. récupérer le projet depuis le SVN en tant que Dynamic Web Project (changez le _default output folder_ par target\classes).
2. modifier les propriétés du projet. Voir images ci-après.
3. vérifier que le dossier webapp est toujours selectionné (propriétés du projet / JAVA build path)
4. enfin, lancer la commande eclipse:eclipse afin de mettre à jour les paramètres de votre projet dans eclipse