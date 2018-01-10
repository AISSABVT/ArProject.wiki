# Résultat final

Le temps pour le projet étant arrivé à sa fin, le projet fini avec.
Pour l'instant l'A.R par géolocalisation ne marche pas car il y a un problème entre la récupération des données gps récupérer de la base de données (des strings) qui sont comparées aux données du natel (des floats).

Pour reproduire le projet il suffit désormais d'unity qui intègre désormais vuforia,et le principe est relativement simple.
Le retour de la page web (voir partie web) est fonctionnelle il faut juste trouver comment transformer dans le code qui reçoit ces donnée les valeur retourne (qui sont des strings) en float et faire le comparatif avec une précision pour englober une zone. Vuforia n'étant plus utiliser que pour recevoir le flux vidéo puis l'ajout d’éléments que ce soit 3D ou ui se font par leur activation dans la scène d'unity en fonction des données GPS (si dans la zone affiche l’élément).

Si l'on veut utiliser l'A.R avec des tags et pas avec de la geolocalisation (du moins au moment où j'écris ces lignes) l'image doit d'abord être enregistrer sur le site de vuforia puis peut être activer par le biais d'une id.