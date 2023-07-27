Le code nécessite 2 sources de données auxquelles je vais assigner ici un nom afin de faciliter les choses. Il est très important de tenir à jour ces deux sources puisque si elles ne le sont pas, les données affichées risquent d’être divergentes. 
Attention, il ne faut pas qu’il y ait de lignes vides au milieu des données, le programme cherche la dernière ligne pleine afin de définir combien de données il a à traiter. 

<img width="403" alt="image" src="https://github.com/l3ochan/Affichagetravaux/assets/81470534/23c68162-a5ae-457a-b4d1-f4b3c5af8c5f">

Ici le programme le traiterai les données que jusqu’à la ligne 613


***

### Source 1 « Source principale »

L’onglet de classeur bleu « Planning commun des travaux DDP » est la source de données pour **l’affichage par bâtiments**. C’est-à-dire que par exemple si un utilisateur souhaite visionner les données pour le **bâtiment Alpha et seulement le bâtiment Alpha**, les données seront prélevées ici. De plus s’il souhaite visionner les données pour ce que j’appelle les **bâtiment multiples** (ex BA-BB) les données seront aussi prélevées ici.
Vous noterez que sur la carte il n’y a pas de boutons pour ces bâtiment multiples, si un utilisateur clique sur BA, il lui sera aussi affiché les données pour le bâtiment BA-BB. 
Pour maintenir la source principale à jour, cette dernière est en fait la feuille de classeur qui a toujours servi (feuille nommée « Planning commun des travaux DDP »), les personnes qui la remplissent n’ont pas besoin de changer leur manière de travailler mais doivent **systématiquement** utiliser la liste déroulante pour choisir le nom de bâtiment (**Il est très important d’utiliser la liste** car des espaces sont présents avant et après les noms des bâtiments afin que la chaine de caractère soit correctement différenciables par le code. Si la liste n’est pas utilisée, les utilisateurs s’exposent au risque que leur entrée ne soit pas affichée sur l’écran.) et la semaine affichée doit être celle que l’on souhaite visionner sur l’écran en salle permis car le numéro et les jours de la semaine ainsi que le planning sont prélevés sur les cellules visibles entre M1 et NS1 (colonnes des semaines).

***

### Source 2 « Source Tout bâtiments »

L’onglet de classeur Orange « Source affichage tout bâtiments » est la source de données pour l’affichage tout bâtiments. C’est-à-dire que si un utilisateur souhaite visionner les données pour toutes les zones à la fois, les données seront prélevées ici. 
Pour mettre à jour la source tout bâtiments, suivez la procédure suivante, une vidéo est meilleure que du texte : https://youtu.be/YBCcTJ_mzt0

Le code pour cette source de données ne prend pas en compte les données rentrées dans la source tout bâtiments. Il se contente simplement d’afficher toutes les données dans cette feuille de calcul. Attention comme pour la source principale, il ne doit pas y avoir de saut de ligne, sinon les données à la suite de ce saut de ligne risquent d’être ignorées.
