Welcome to the MenuFromProject-Qgis-Plugin documentation and wiki pages!

# MenuFromProject-Qgis-Plugin (English version)
===========================

That plugin provides a convenient way to add prestyled and preconfigured frequently used layers using dropdown menus built by simply reading existing QGIS projects

Styling, actions, labeling, metadata - every layer options in fact except joins - are reused as defined in source .qgs projects



## How to use it ?
----------------
### 1- Set up a classical qgis project somewhere
Save a project somewhere with some styling, labeling, and so on.
If you want some hierarchical menu, just use groups and sub groups in layer's panel, they will be reused to build the same hierarchical menu. 

_Tip_ : _create an empty group named "-" to build a separator line in dropdown menu_

_Note_: _If you want users to access that project, save it to a shared network place, better read only fo users except for the project administrator. Using a version control system could be a very good idea here._

### 2 - Configure the plugin to read those projects

* Go to menu / Plugins / Layer menu from project :
![Open plugin configuration window](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/config_window_access_en.png)

![configuration window](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/config_window_en.png)

*Press "+" button to add a .qgs project to the list. 
You can change the alias that will be the menu name in QGIS

Following options are available:
* _Show title and abstract in tooltip_ : this is a convenient way to show some metadata to end users before they add it o the working session even if they don't know that metadata are available in layer properties
* _Load all layers item_: adds an entry at the end of every menu's node that allow user to load all menu items at once. Very useful when you want to load all topo maps for every zoom level for instance.
* _Create Group_ : Layer will be added inside a group, taking the name of the menu node. 

When the plugin is configured (choice of a project via the plugin menu), a new menu appears, based on all the layers that contain the original project.
![dropdown menu en](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/drop_down_menu_en.png)



When adding all layers from "Version Niveau de Gris" folder render like this in layer's tree:
![](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/add_group_option_en2.png)

![](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/add_group_option_fr.png)


#########################################################################


#MenuFromProject-Qgis-Plugin (Français)
======================================

Cette extension pour QGIS permet de construire automatiquement des menus déroulants permettant d'ajouter des couches pré-stylées définies dans des projets QGIS externes. 
Tous les paramètrages des couches, le style, les étiquettes, les actions, les métadonnées.. sont conservées. La maintenance se résume à la gestion de quelques projets QGIS centralisés. 
	

##Comment l'utiliser?
-------------------

Lorsque le plugin est configuré (choix des projets et attribution d'un nom associé via le menu Extensions - Layers menu from projects), de nouveaux menus apparaissent, pour chacun des projets sélectionnés. Chaque item de menu correspond alors à une couche du projet et déclenche son ouverture.

![](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/config_window_fr.png)
Astuce : des séparateurs seront crées à l'emplacement des groupes de couche nommés "-" dans le projet original.
![](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/add_all_option_fr.png)

L'option du plugin "option de menu 'tout ajouter'", si elle est cochée permet de charger l'ensemble des couches d'un même niveau de sous-menu

L'option "Créer un groupe au chargement de la couche" place la nouvelle couche sous un groupe portant le nom du menu 
![](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/add_group_option_fr.png)

# Démo 

![](https://raw.githubusercontent.com/xcaeag/MenuFromProject-Qgis-Plugin/master/menu_from_project/doc/menu-tuto-en.gif)
