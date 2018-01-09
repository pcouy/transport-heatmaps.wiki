Ceci est le *process book* du projet.

Afin de se répartir les tâches, on découpe le travail en fonctions dont les formats d'entrées et de sorties sont bien définis. Ainsi, chacun peut travailler sur une fonction sans dépendre du travail des autres.

* Une fonction `plotMap()` qui prend en entrée un ensemble de polygones geoJson ou topoJson ainsi, un tableau associant une valeur numérique par polygone et par intervalle de temps (liste d'objets JSON `{polygon_id: ##, value: ##, time_begin: timestamp, time_end: timestamp}`), et l'id du SVG dans lequel la carte est dessinée. La fonction doit-être fonctionner que la carte ait déjà été dessinée ou non.
* Une fonction `plotCalendar()` qui prend en entrée le tableau (liste d'objets JSON `{polygon_id: ##, value: ##, time_begin: timestamp, time_end: timestamp}`) et l'id d'un SVG, et affiche la *calendar heatmap* dans le SVG indiqué.
* Une fonction `surprise()` qui prend en entrée deux tableaux associant polygone, temps et valeur numérique et renvoyant un tableau associant polygone, temps et surprise (si on veut se restreindre à une fenêtre temporelle, le filtrage doit-être antérieur à l'appel de cette fonction)
* Une fonction `coordsToPolygons()` qui prend en entrée une liste  de points sous forme d'objets JSON `{lat: ##, long: ##}` et un ensemble de polygones et renvoie la liste des polygones auxquels appartiennent chaque point (ordonnée comme la liste de points passée en entrée)



# Définition des tâches

## Préparation des données

### Transformation des données continues (latitudes/longitudes) en données modales (district)
### Calcul de la surprise d'un jeu de données par rapport à un autre

## Visualisation des données

### Heatmap géographique
### Heatmap temporelle

## Interface de sélection des données