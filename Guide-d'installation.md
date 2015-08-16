# Guide d'installation

## JAVA JRE

Il vous faudra installer la version la plus récente de JAVA JRE 1.8. 
Cette application est disponible :
* Pour Windows : https://www.java.com/fr/download/
* Pour linux à base Debian : http://www.webupd8.org/2014/03/how-to-install-oracle-java-8-in-debian.html

## RabbitMQ

Il vous faudra installer la version la plus récente du serveur RabbitMQ.
La procédure d'installation est disponible :
* Pour Windows : https://www.rabbitmq.com/install-windows.html
* Pour linux à base Debian : https://www.rabbitmq.com/install-debian.html

Il vous faudra en plus activer le plugin de management : https://www.rabbitmq.com/management.html

Enfin vérifiez que vous avec bien accès à la console de management en vous rendant : http://VOTRE-IP:15672/ et en utilisant :
* Login : guest
* Password : guest

### Toubleshooting

Si lorsque vous essayez de vous connecter avec guest/guest vous avez une message _login failed_, procédez comme il suit :
* Pour Windows : TODO
* Pour linux : `echo "[{rabbit, [{loopback_users, []}]}]." > /etc/rabbitmq/rabbitmq.config && service rabbitmq-server restart`