Le panneau latéral gauche (mode bureau) et le panneau inférieur (mode mobile) contiennent les informations suivantes : 
* Résultat de recherche
* Résultat d'interrogation de la carte (mapQuery)
* Légende

![image](https://github.com/infra-geo-ouverte/igo2-quebec/assets/90412486/df5880b1-e579-4c36-a23b-cd80bf142df6)

## Comportement ##
La gestion de l'affichage de ces informations est géré par des inputs booléens et outputs, voici les principaux : 

### Inputs ### 
* searchInit : affichage des résultats de recherche
* mapQueryClick : affichage de l'interrogation de la carte
* openPanelLegend : affichage de la légende
* panelOpenState : état du panneau ouvert ou fermé
* expanded : état du panneau inférieur ouvert ou fermé

### Outputs ###
* closeQuery : fermer le résultat d'interrogation de la carte lorsque l'utilisateur ferme avec le bouton X
* toggleLegend : fermer ou ouvrir la légende au clic du bouton
* closeLegend : fermer la légende lorsque l'utilisateur ferme le panneau

Le comportement du panneau inférieur diffère légèrement du panneau latéral en fonction du comportement du clavier sur les appareils mobiles.

## Configurations ##
