### ⚠Disclaimer
Avant toute chose, Ce code est fourni tel quel et pourrait causer des dommages sur votre document voire de la perte de données, assurez vous d'avoir effectué une sauvegarde de vos données avant de commencer le processus d'installation. 
Cela étant dit, passons à l'installation

***

### ⬇️Téléchargement

Téléchargez le code à ce lien en cliquant [ici](https://github.com/l3ochan/Affichagetravaux/archive/refs/heads/main.zip) vous téléchargerez aussi le script de mise à jour ainsi que toutes les déclinaisons du code (feuille séparée ou feuille commune pour stockage/traitement données)

***

### 📒Installation Excel

1. Décompressez le .7z contenu dans l'archive téléchargée. Le mot de passe est le même que celui pour retirer les protections sur les cellules de ce même document. Ouvrez ce fichier. 
2. Copiez les données, la feuille de classeur Source affichage tout bâtiments doit être tenue a jour manuellement avec les mêmes données que Planning commun des travaux DDP
3. Créez vos boutons, sur l'Accueil Affichage, si votre bâtiment est un bâtiment simple (ex Bâtiment Alpha), vous devez assigner la macro "Boutons_choix_bat" à votre bouton. Si c'est un bâtiment multiple (ex BA qui fait partie du groupe BA-BB) il faut assigner "Multibatbut"

Le code de la feuille excel est désormais opérationnel.

***

### 💻Installation Bat
Le fichier bat se situe dans `.../Affichagetravaux/maj/UpdateAffichage`
1. Déplacez le dossier contenant le bat dans un endroit sûr sur le PC, il ne doit pas être modifié par un des utilisateurs. CE dossier contient en plus du .bat un exécutable qui est nécessaire à la mise a jour du document et qui doit rester dans le même dossier que le .bat
2. Clic droit/Editer sur le fichier bat, assurez vous que le nom du fichier est correct à la ligne 7, et à la ligne 17
3. Assurez vous que le lien direct de téléchargement est correct ligne 9. 
Pour obtenir un lien direct sur sharepoint, 
Il faut le lien de base du site du sharepoint (root du site) par exemple `https://yourorganization.sharepoint.com/sites/yourSite`

Il faut ensuite le chemin d'accès au fichier, ce sont les dossiers sur lesquels vous devez cliquer à partir de l'endroit ou vous mène le lien que vous avez obtenu précédamment. Ce chemin d'accès ne peut pas contenir d'autres charactères que des caractères ASCII (pas d'accents, de signes appart des shash entre les différents dossiers). Enfin il doit se terminer par le nom_du_fichier.son_extension.
Exemple : `Documents partages/Reunion de coordination/Test Planning.xlsm`
Vous mettez les deux à la suite et vous avez votre lien direct: `https://yourorganization.sharepoint.com/sites/yourSite/Documents partages/Reunion de coordination/Test Planning.xlsm`
Testez le en le collant dans votre barre d'url, le fichier devrait se télécharger sans opération supplémentaire de votre part. Si ce n'est pas le cas, vérifiez votre lien. 
Pour son exécution automatique, il faut importer la tâche `Maj planning.xml` dans le planificateur de tâches Windows. Voir rebrique [🤖Installation Exécution auto](https://github.com/l3ochan/Affichagetravaux/wiki/%E2%AC%87%EF%B8%8FInstallation#installation-ex%C3%A9cution-auto)

***
### 🍵Installation Caffeine

Ce programme est livré avec le logiciel Caffeine qui permet de simuler des appuis de touches toutes les minutes afin d'empêcher le pc qui sert à l'affichage de se mettre en veille ou de se verrouiller. Pour l'installer il vous suffit de mettre le dossier le contenant dans un endroit sur (le programme est dans le même dossier que le .bat, il faut le laisser dans ce même dossier). Pour le démarrer automatiquement en même temps que l'ordinateur il faudra importer la tâche `caffeine.xml` dans le planificateur de tâches et mettre le déclencheur "A l'ouverture de la session". Voir [🤖Installation exécution auto](https://github.com/l3ochan/Affichagetravaux/wiki/%E2%AC%87%EF%B8%8FInstallation#installation-ex%C3%A9cution-auto) pour plus d'infos.

***

### 🤖Installation Exécution auto

Suivez la procédure décrite dans cette vidéo : https://youtu.be/qrQjdiZ1oIQ

***

### 🤖Quelques informations à propos d'Actiona

Ce programme est fourni avec un exécutable `Automate_loginAndExcel.exe` ce petit logiciel effectue des actions clavier/souris sur l'affichage lorsque le document d'affichage à jour à été téléchargé (pour remettre le document d'affichage sur la carte). Néanmoins des modifications sur la position des clics pourrait s'avérer nécessaire. Par conséquent, je fournis aussi le fichier modifiable `Automate_loginAndExcel.ascr` qui peut être modifié avec le logiciel Actiona disponible en téléchargement [ici](https://www.jmgr.net/download/135/actiona-3.10.0-windows-64bit.7z). 
Pour effectuer les modifications procédez comme ceci : 
1. Téléchargez `Automate_loginAndExcel.ascr` et [actiona-3.10.0-windows-64bit.7z](https://www.jmgr.net/download/135/actiona-3.10.0-windows-64bit.7z) (même lien qu'au dessus) 
2. Décompressez `actiona-3.10.0-windows-64bit.7z`et ouvrez `actiona.exe` sous `.../actiona-3.10.0-windows-64bit.7z/actiona.exe`
3. Une fois le logiciel ouvert, allez à Fichier/Ouvrir script et allez chercher `Automate_loginAndExcel.ascr`
4. Effectuez les modifications nécessaires
5. Allez à Fichier/Exporter/Exécutable (SFX) et enregistrez le sous le nom `Automate_loginAndExcel.exe`
6. Une boîte de dialogue s'ouvre, ne changez rien, cliquez simplement sur OK 
7. Une fois l'exportation terminée, fermez actiona, vous pouvez enregistrer ou non vos modifications. 
8. Remplacez `.../maj/UpdateAffichage/Automate_loginAndExcel.exe` par celui que vous venez d'exporter. 


Voilà, vous êtes prêt 🥳🥳