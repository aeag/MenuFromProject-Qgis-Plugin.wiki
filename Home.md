Welcome to the MenuFromProject-Qgis-Plugin documentation and wiki pages!

# MenuFromProject-Qgis-Plugin (English version)
===========================

That plugin provides a convenient way to add prestyled and preconfigured frequently used layers using dropdown menus built by simply reading existing QGIS projects

Styling, actions, labeling, metadata - every layer options in fact except joins - are reused as defined in source .qgs projects



## How to use it ?
----------------
### set up a classical qgis project somewhere
Save a project somewhere with some styling, labeling, and so on.
If you want some hierarchical menu, just use groups and sub groups in layer's panel, they will be reused to build the same hierarchical menu. 
_Tip : create an empty group named "-" to build a separator line in dropdown menu_

_Note: If you want users to access that project, save it to a shared network place, better read only fo users except for the project administrator. Using a version control system could be a very good idea here. _

### configure the plugin to read those projects

* in menu / Plugins / Layer menu from project :


When the plugin is configured (choice of a project via the plugin menu), a new menu appears, based on all the layers that contain the original project.

Option of the plugin "Load all layers item" if it is checked load all the layers of the same level submenu
Create group" option put the new layer in a group with the name of the parent level menu 



#########################################################################


#MenuFromPro# ject-Qgis-Plugin (Français)
======================================

Cette extension pour QGIS permet de construire automatiquement des menus déroulants permettant d'ajouter des couches préstylées définies dans des projets qgis externes. 
Tous les paramètrages des couches, le style, les étiquettes, les actions, les métadonnées.. sont conservées. La maintenance se résume à la gestion de quelques projets QGIS centralisés. 
	
La documentation complète est ici: 
https://github.com/xcaeag/MenuFromProject-Qgis-Plugin/wiki

##Comment l'utiliser?
-------------------

Lorsque le plugin est configuré (choix des projets et attribution d'un nom associé via le menu Extensions - Layers menu from projects), de nouveaux menus apparaissent, pour chacun des projets sélectionnés. Chaque item de menu correspond alors à une couche du projet et déclenche son ouverture.

Astuce : des séparateurs seront crées à l'emplacement des groupes de couche nommés "-" dans le projet original.

L'option du plugin "option de menu 'tout ajouter'", si elle est cochée permet de charger l'ensemble des couches d'un même niveau de sous-menu
L'option "Créer un groupe au chargement de la couche" place la nouvelle couche sous un groupe portant le nom du menu 