# Guide utilisateur
Afin d'utiliser au mieux l'application, il est nécessaire de fournir les bonnes données. En tant qu'utilisateur, il faudra que vous fournissiez :  
1. une adresse mail valide,  
2. deux images carrés (de la même dimension), en niveau de gris, au format RAW,  
3. votre choix de traitement.  

***  

## Comment créer mes deux images ?  

### Irfanview  
Nous vous recommandons d'utiliser le logiciel [irfanview](http://www.irfanview.com/).  
Pour cela, il vous faudra installer :  
1. la base du logiciel : http://www.irfanview.com/main_download_engl.htm  
2. ainsi que les plugins : http://www.irfanview.com/plugins.htm  

### Convertir une image  
Prenons cette image comme exemple :  
![Image Exemple](http://www.cloud-experience.fr/wp-content/uploads/2014/09/openstack_summit.png)  

1. Ouvrez votre image à l'aide d'irfanview.  
2. Faites shit+c, et paramétrez _Custom ratio_ à 1.0. Vous pouvez ensuite choisir la largeur (width) et le hauteur (height) de la sélection. Faites _Save and apply to image_. Si vous n'êtes pas satisfait du positionnement de la sélection, cliquez simplement sur un des bords du carré blanc et aidez-vous des flèches du pavé directionnel de votre clavier.  
[Image Carré](https://drive.google.com/file/d/0B0Ct-G0yifWteGY2dkpKd21MYU0/view?usp=sharing)
3. Une fois la sélection ajusté à votre goût, cliquez sur _Edit_ et sélectionnez _Crop Selection (Cut out)_.  
[Image Découpé](https://drive.google.com/file/d/0B0Ct-G0yifWtTWF3OUZ1SDBUaW8/view?usp=sharing)
4. Puis allez dans _Image_ et choisissez _Convert to Grayscale_.  
[Image Greyscale](https://drive.google.com/file/d/0B0Ct-G0yifWtMy11clp4T2F2amM/view?usp=sharing)
5. Enfin, allez dans _File_, _Save As..._,  
[Image Save As](https://drive.google.com/file/d/0B0Ct-G0yifWtRFhXLURwbHlyS1k/view?usp=sharing)
6. choisissez RAW et enregistrez l'image.  
[Image Save As Raw](https://drive.google.com/file/d/0B0Ct-G0yifWtWThjMGV2b3RiTXM/view?usp=sharing)

Voilà, vous avez créé une image carré, en niveau de gris et vous l'avez enregistré au format RAW.

## Comment ouvrir une image RAW ?

Pour ouvrir une image RAW, nous allons une nouvelle fois utiliser [Irfanview](https://github.com/itesciaoss/itesciaoss/wiki/Guide-utilisateur#irfanview).

1. Sélectionnez votre image et ouvrez la avec Irfanview.  
[Ouvrir Raw](https://drive.google.com/file/d/0B0Ct-G0yifWtZW55WGdibGcwaXM/view?usp=sharing)
2. Indiquez la largeur (width) et la hauteur (height) de votre image, dans notre cas 320 pixels. Veillez aussi à ce que _8 BPP_ soit sélectionné.  
[Image dimensions](https://drive.google.com/file/d/0B0Ct-G0yifWtc0R6UzNmRHppazg/view?usp=sharing)
3. Cliquez sur _OK_ et visualisez votre image.  
[Hello World :)](https://drive.google.com/file/d/0B0Ct-G0yifWtalpFZVhTWklvN1E/view?usp=sharing)

## Utilisation de l'interface web

L'interface web permet de réaliser les différents traitement à partir d'un formulaire.

Le formulaire doit être intégralement rempli avant d'être soumis.
Les trois étapes du remplissage du formulaire : 

1. Choisir les deux images devant être traitées par le programme.
2. Sélectionner l’opération à réaliser. 
3. Entrer l'adresse email vers laquelle le résultat du programme doit être envoyé.

Une fois le formulaire soumis, l'image traitée est envoyé par email à l'adresse renseignée préalablement.


