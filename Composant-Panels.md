Le panneau latéral gauche (mode bureau) et le panneau inférieur (mode mobile) contiennent les informations suivantes : 
* Résultat de recherche
* Résultat d'interrogation de la carte (mapQuery)
* Légende

![image](https://github.com/infra-geo-ouverte/igo2-quebec/assets/90412486/df5880b1-e579-4c36-a23b-cd80bf142df6)

## Comportement ##
La gestion de l'affichage de ces informations est géré par des inputs booléens et outputs, voici les principaux : 

### Inputs ### 
* **searchInit** : affichage des résultats de recherche
* **mapQueryClick** : affichage de l'interrogation de la carte
* **openPanelLegend** : affichage de la légende
* **panelOpenState** : état du panneau ouvert ou fermé
* **expanded** : état du panneau inférieur ouvert ou fermé

### Outputs ###
* **closeQuery** : fermer le résultat d'interrogation de la carte lorsque l'utilisateur ferme avec le bouton X
* **toggleLegend** : fermer ou ouvrir la légende au clic du bouton
* **closeLegend** : fermer la légende lorsque l'utilisateur ferme le panneau

Le comportement du panneau inférieur diffère légèrement du panneau latéral en fonction du comportement du clavier sur les appareils mobiles.

## Configurations ##
*  **hasLegendButton** _boolean_. **true** : afficher le bouton de légende dans la carte
* **legendInPanel** _boolean_. En mode bureau, afficher la légende dans : **true** : les panneaux / **false** : dans la fenêtre de dialogue
* **addFeaturetoLayer** _boolean_. Dans le résultat de recherche, le bouton ajouter l'objet dans une couche **true** : afficher le bouton / **false** : ne pas afficher le bouton.  

![image](https://github.com/infra-geo-ouverte/igo2-quebec/assets/90412486/f72cef2f-d47a-4b2e-a7b2-a2a4f0373f63)

* **customFeatureTitle** _boolean_. Le titre de la fenêtre d'interrogation de la carte **true** : un nom défini dans le fichier de traduction / **false** : le nom de la couche (par défaut dans IGO2)
* **minSearchTermLength** _number_. Dans une recherche, le nombre de caractères minimums écrits dans le searchbar avant d'initier une recherche. Par défaut : **2**.
* **customFeatureDetails** _boolean_. **true** : utiliser le composant "feature-details-custom" pour afficher des informations personnalisées tels que des tableaux, graphiques, etc / **false** : utiliser le composant feature-details par défaut avec le template de style tableau (conforme au système de design) qui affiche chacun des attributs de l'élément. La condition est dans le template de "feature-info".  

## Imports locaux de la lib ##
Certains fichiers ont été importés localement au besoin, il suffit de changer les référence pour utiliser ceux de [IGO2-Lib](https://github.com/infra-geo-ouverte/igo2-lib)
* **[SearchState](https://github.com/infra-geo-ouverte/igo2-lib/blob/5733396a7eb7b074462613bf0a013118e28e857d/packages/integration/src/lib/search/search.state.ts)** permet de personnalisé la surbrillance des objets sélectionnés dans la carte.
* **[iCherche](https://github.com/infra-geo-ouverte/igo2-lib/blob/5733396a7eb7b074462613bf0a013118e28e857d/packages/geo/src/lib/search/shared/sources/icherche.ts)** permet de personnaliser les sources de recherche
* **[SearchResultTool](https://github.com/infra-geo-ouverte/igo2-lib/blob/5733396a7eb7b074462613bf0a013118e28e857d/packages/integration/src/lib/search/search-results-tool/search-results-tool.component.ts)** permet de personnaliser le comportement de la recherche

## Notes additionnelles ##
Dans le composant "feature-details", la variable "title" est utilisée pour le tooltip dans [SearchResultsItemComponent](https://github.com/infra-geo-ouverte/igo2-lib/blob/5733396a7eb7b074462613bf0a013118e28e857d/packages/geo/src/lib/search/search-results/search-results-item.component.html#L5) lorsque l'utilisateur survole un attribut. Il serait intéressant dans le futur de pouvoir remplacer cette variable par une méthode qui permettrait de personnaliser le tooltip selon l'attribut (ex : afficher le nom complet de la clef de l'attribut tronqué / détails additionnels tels que l'unité de mesure)