# Guide d'installation
## Partie applicative

> L'application est uniquement fonctionnelle sur les environnements Windows pour le moment.

### 1. JAVA JRE

Il vous faudra installer la version la plus récente de JAVA JRE 1.8. 

#### 1.1. Pour Windows
- Téléchargez et exécuter le programme d'installation disponible [ici](https://www.java.com/fr/download/).  

Un mode opératoire est disponible [ici](https://drive.google.com/file/d/0B0Ct-G0yifWtYS1JTHJza3hQSEE/view?usp=sharing)

#### 1.2. Pour Linux à base Debian
Suivez la procédure décrite [ici](http://www.webupd8.org/2014/03/how-to-install-oracle-java-8-in-debian.html).

### 2. RabbitMQ

Il vous faudra installer la version la plus récente du serveur RabbitMQ.

#### 2.1. Pour Windows
- Suivez les instructions disponibles [ici](https://www.rabbitmq.com/install-windows.html).  
- Veillez à ne pas oublier l'installation d'Erlang, ainsi que vérifier que le chemin d'Erlang est bien présent dans les variables environnements (exemple : `ERLANG_HOME c:\Program Files\erl6.3`).  

Un mode opératoire est disponible [ici](https://drive.google.com/file/d/0B0Ct-G0yifWtUVYzZGs1QURoS2c/view?usp=sharing)

#### 2.2. Pour Linux à base Debian
Suivez les instructions disponibles [ici](https://www.rabbitmq.com/install-debian.html).

#### 2.3. Plugin de management

Il vous faudra en plus activer le plugin de management, la procédure et décrite : à la fin de [ce document](https://drive.google.com/file/d/0B0Ct-G0yifWtUVYzZGs1QURoS2c/view?usp=sharing), ou sur le site de RabbitMQ [ici](https://www.rabbitmq.com/management.html).  

Enfin vérifiez que vous avez bien accès à la console de management en vous rendant : http://VOTRE-IP:15672/ et en utilisant :  
- Login : guest  
- Password : guest  

##### 2.3.1. Toubleshooting  

Si lorsque vous essayez de vous connecter avec guest/guest vous avez une message `login failed`, procédez comme il suit :  
- Pour Windows : [Solution pour windows](http://stackoverflow.com/a/23794494)  
- Pour linux : `echo "[{rabbit, [{loopback_users, []}]}]." > /etc/rabbitmq/rabbitmq.config && service rabbitmq-server restart`  

## Partie interface utilisateur (IHM)  

### 1. Apache Tomcat  
Un mode opératoire est disponible [ici](https://drive.google.com/open?id=0B8Bu5LAuYXA-WlFsMGVrQ3Z0ekE).