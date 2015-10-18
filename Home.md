
Expenses par Michel El Hajj 1049 bek

Les étapes pour commencer avec:

1.	Installer le Wamp contenant phpmyadmin pour faire la connection.
2.	Installer la dernière version du Netbeans avec le SDK convenable qu’on le puisse trouver sur : https://netbeans.org .
3.	Créer la database « expenses » dans la page http://localhost/phpmyadmin/index.php?db=expenses&token=5740d607a2ecb28d9a0b2f9625e33ead#PMAURL:server=1&target=main.php&token=5740d607a2ecb28d9a0b2f9625e33ead et les tables Users , Categories, Operations.
4.	Créer un nouveau projet dans netbeans: Java Web , Project : Web Application en utilisant GlassFish Server 4.1 comme server , Java EE 7 Web comme Java EE Version et JavaServer Faces comme Framework .
5.	Selectionner PrimeFaces comme JSF component pour server ce projet.
6.	Etablir la connection dans la partie “services” en laissant le user « null » password « null » et le port : 3306.
7.	Ajouter un nouveau serveur pour commencer le travail dans GlassFish.

Codage :

On lance le NetBeans après avoir créé la database dans phpmyadmin et en laissant le wamp ouvert. Puis, on commence à créer un nouveau projet comme suit :
New project -->java web -->web application (choisir un nom pour le projet et une location)
Server and settings--> glassfish server avec java EE 7 web.
Framework --> javaServer faces --> Components --> PrimeFaces.
Puis, on passe vers « services », on clique sur databases et on fait une nouvelle connection pour établir une connection avec la database. Enfin, on lance le glassfish dans « servers ».
Maintenant, on commence par créer les entités comme suit :
Web pages --> new--> entity class from database : on choisit les tables et on nomme le package de notre web application.
Ensuite, source packages --> new jsf pages from entity classes : on fait add all.

Après, j’ai créé la page login qui contient le css pour une présentation présentable tout en faisant quelques modifications dans la page « OperationsController.java » comme nous montre la figure suivante :
(https://photos-2.dropbox.com/t/2/AADBzkiZ0cm73WLQXHJVQzH9yiH1-INo3U390W9IQ_-YFQ/12/90852572/jpeg/32x32/1/_/1/2/figure1.jpg/EM-Sz0YYwhsgASgB/UIaeGcr1MOHV-TIHJ0XrCaYijSMsurG0qsQ_9CmOgm4?size=1024x768&size_mode=2)
Ensuite, pour finir la sécurité, il faut visiter Glassfish:
Glassfish --> view domain admin console --> JDBC Resources : ajuster le pool name comme le pool name créé pour ce projet.
(https://photos-3.dropbox.com/t/2/AABlLpRLaD2SZ6Z7IGJk88jneRn2R-G_pJDhYCWsdyBRYw/12/90852572/jpeg/32x32/1/_/1/2/figure2.jpg/EM-Sz0YYwhsgASgB/O6nf9UA3-ZD2AjLZOIRhPcEi0tYGTfvZGs-yfP6lkWA?size=1024x768&size_mode=2)
 

JDBC Connection Pools, choisir le « resource type » convenable.
https://photos-5.dropbox.com/t/2/AAAFI3zW1b133yTO5THhwV3SaBYrNJvchd00edjKxwkFXQ/12/90852572/jpeg/32x32/1/_/1/2/figure3.jpg/EM-Sz0YYwhsgASgB/olDLCq2XGatvHlYRL1osl-IF7kBolQ1LaIHEbF9bCqE?size=1024x768&size_mode=2
 

Puis, j’ai créé un Realms dans glassfish :
Configurations --> Security --> jdbc-realm : remplir les cases nécessaires avec les bonnes informations en utilisant le cryptage AES pour le mot de passe pour éviter le sniffing comme nous montre la figure suivante :
https://photos-3.dropbox.com/t/2/AADfsmWWshVMMWny0gDPUwEVse6Z94zYTj02r1qvZUoyMA/12/90852572/jpeg/32x32/1/_/1/2/figure4.jpg/EM-Sz0YYwhsgASgB/kc_jm1PiWWSgZOsf0ZUYxAxNlQlsP5Ly8kgyQKIZz_0?size=1024x768&size_mode=2
 
Maintenant, il faut repasser à NetBeans pour faire des modifications dans le web.xml.
On passe à la partie « security », dans la partie « login configuration » on appuie sur « form » et on note la « form login page » et la « form login error » tout en mentionnant le realm name. Puis, on passe à la partie « security roles » qui sont dans notre cas admin ou user mentionné respectivement par le flag 1 et 0. Enfin, on avance vers « security constraints » pour ajouter les contraintes nécessaires à ce projet comme nous montre les figures suivantes :
https://photos-3.dropbox.com/t/2/AAAYITuGFUkFZY6vhlJhX78kOaGU1m-G6d1T4tv6ui46dQ/12/90852572/jpeg/32x32/1/_/1/2/figure5.jpg/EM-Sz0YYwhsgASgB/4rvhj1V_2lIztH1GbWAJCb39VkZM9qsRh-w3LkjxZqg?size=1024x768&size_mode=2
 
https://photos-2.dropbox.com/t/2/AACQqecH9GAtobKw3T8-ZMPszeX0I4p-WyQp6JK2_NREEQ/12/90852572/jpeg/32x32/1/_/1/2/figure6.jpg/EM-Sz0YYwhsgASgB/0QXRKEyV6mR7iiTko1mM0Xiz7IaZv-uDpSkmh9DTMW4?size=1024x768&size_mode=2 


 

La dernière étape est le “iReport” où j’ai ajouté les librairies nécessaires pour le bon fonctionnement avec les « plugins » relatives. 
Web pages --> new --> report wizard : je choisis le design qui me plait puis je sélectionne le querry que je veux faire et je fais les modifications dans report.jrxml.

https://photos-2.dropbox.com/t/2/AADgalQ4pO7ZdWOQcycR9TnQAoFRUSCP2mVYzLN0ZBCqqQ/12/90852572/jpeg/32x32/1/_/1/2/figure7.jpg/EM-Sz0YYwhsgASgB/8ocxSELoFDToB736bYedUkg11CeelNctauvDWVZ70Ng?size=1024x768&size_mode=2 


Les notions nouvelles dans ce petit projet:

Il y a deux notions importantes :
1- l’insertion du j security check.
2- le iReport.
Dans ce rapport je veux parler du iReport un peu en détail.

1- l’insertion du j security check :
Le jsecurity check est une technologie très importante car elle nous aide pour arrêter le sniffing facile d’un hacker. Cela est fait par la manière suivante : chaque fois qu’un user fait un login, une session id est envoyée vers le user comme un cookie. En tant que le serveur voit ce cookie chez le user tout est bien. A l’instant où le user termine son travail, le serveur ne voit pas ce cookie par la suite cette id est détruite.

2- le iReport.

Le iReport est un éditeur du jasperReports qui nous permet de visualiser nos informations en plusieurs formats faciles à lire. Cela est faisable à l’aide de ces librairies intégrées. Les jasperReports aident à générer des rapports importants pour le business.
Ils génèrent des factures, des commandes, des rapports d’activités, etc... dans divers formats et selon nos données. 
Le iReport est facile et simple à utiliser, il ne nécessite pas de pc à hauts performances, ni une version avancée d’un programme spécifique. Il a besoin d’un driver pour la base de données, n’importe quel OS et un jdk. N’importe qui sache un peu de SQL et de java pourra l’utiliser.
Le jasperReports crée un fichier .jrxml (jasper report xml) qui est semblable à un fichier xml. C’est le fichier qui sera compilé pour avoir le format d’un rapport et les différentes cases et résultats voulus par le programmeur. 
A partir de ce fichier, nous pouvons produire des différents types de fichiers comme pdf, RTF, xls et d’autres.
Chaque rapport est capable d’utiliser une database comme source de données et peut accepter une seule requête. Mais, nous avons la possibilité de produire des sous rapports.
Le rapport peut être composé d’un texte, d’un tableau, des images, des graphes etc…

Le rapport est composé de 9 parties jusque iReport 2.0.1, 10 au-delà, que nous allons détailler.
Ces parties sont:

•	Background : l'arrière-plan du rapport (logo, etc ...)

•	Title (Titre)

•	PageHeader (en-tête de page)

•	ColumnHeader (en-tête de colonne)

•	Detail (corps du rapport)

•	ColumnFooter (pied de colonne)

•	PageFooter (pied de page)

•	LastPageFooter (pied de la dernière page)

•	Summary 

•	No-Data (depuis 2.02) : Ce qui sera affiché sur demande quand la requête SQL (par exemple) ne renvoie rien


