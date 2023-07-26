Avant toute chose, Ce code est fourni tel quel et pourrait causer des domages sur votre document voire de la perte de données, assurez vous d'avoir éffecté une sauvegarde de vos données avant de commencer le processus d'installation.


### Téléchargement

Téléchargez le code à ce lien en cliquant [ici](https://github.com/l3ochan/Affichagetravaux/archive/refs/heads/main.zip) vous téléchargerez aussi le script de mise à jour ainsi que toutes les déclinaisons du code (feuille séparée ou feuille commune pour stockage/traitement données)

### Installation

1. Ouvrez votre fichier excel.
2. Ouvrez l'éditeur de code VBA en appuyant sur ALT+F11
3. Extractez le code et importez le code VBA téléchargé en cliquant sur Fichier/Importer
Importez les modules suivant (chemin d'accès à partir du répertoire téléchargé)

    - .../Affichagetravaux-main/excel/boutons/Boutons control.vba
    - .../Affichagetravaux-main/excel/map/Boutons (map).vba
    - .../Affichagetravaux-main/excel/map/UpdateButtonMap.vba
    - .../Affichagetravaux-main/excel/Affichage/Allzones.vba

-----Vous souhaitez utiliser une seulle feuille pour pour l'affichage "par bâtiments"[*](https://github.com/l3ochan/Affichagetravaux/wiki/Mise-à-jour-des-données) -----

Importez

    - .../Affichagetravaux-main/excel/Affichage/affichage.vba   
    - .../Affichagetravaux-main/excel/Affichage/Multibat.vba
Ce code n'est pas tout à faut au point...
Passez à l'étape 4 si vous avez choisi cette solution. 

-----Vous souhaitez utiliser une deux feuilles pour pour l'affichage "par bâtiments"[*](https://github.com/l3ochan/Affichagetravaux/wiki/Mise-à-jour-des-données) -----

Importez

    - .../Affichagetravaux-main/excel/Affichage/NoOther_Source/affichage.vba
    - .../Affichagetravaux-main/excel/Affichage/NoOther_Source/Multibat.vba

Ce code est le plus au point, continuez maintenant avec l'étape 4


4. On va maintenant assigner la feuille de source et de destination. 
Dans les modules Multibat.vba, affichage.vba, Allzones.vba, UpdateButtonMap.vba, et Boutons (map) vous allez devoir changer certaines valeurs pour correspondre à votre feuille de source et de destination. 
Dans Multibat.vba, affichage.vba et Allzones.vba, vous allez devoir changer les valeurs de `sourceSheet` et `destinationSheet`.

Cherchez une ligne qui ressemble à ceci 

`Set sourceSheet = ThisWorkbook.Sheets("Planning commun des travaux DDP")`

Changez `Planning commun des  travaux DDP` par le nom de votre feuille de source.

Cherchez une ligne qui ressemble à ça, c'est la ligne suivante

`Set destinationSheet = ThisWorkbook.Sheets("Multibat Affichage")`

Changez `Multibat Affichage` par le nom de votre feuille de destination, là ou iront vos données.

Le code de Allzones et Multibat sont prévus pour fonctionner sur une feuille qui ressemble à 
<img width="979" alt="image" src="https://github.com/l3ochan/Affichagetravaux/assets/81470534/ecde81b4-f11e-46bd-b9a0-c2d045fbc2c6">



5. Créez vos boutons, vous devez aussi créer un bouton de mise à jour de la carte, des boutons pour désactiver et activer l'interface d'excel, ainsi qu'une 