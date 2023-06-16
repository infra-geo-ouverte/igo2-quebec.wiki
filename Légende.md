- [Configurations de la légende](#configurations-de-la-l%C3%A9gende)
- [Légende dans le panneau latéral](#légende-dans-le-panneau-latéral)
- [Légende dans la fenêtre de dialogue](#légende-dans-la-fenêtre-de-dialogue)
- [Variables du style de la légende dialogue](#variables-du-style-de-la-légende-dialogue)
- [Légende HTML](#légende-html)

# Configurations de la légende
| Configuration | Description |
| --- | --- |
| `hasLegendButton` |  **true :** _(défaut)_ affiche le bouton de légende sur la carte<br> **false :** n'affiche pas le bouton sur la carte |
| `legendInPanel` |  **true :** _(défaut)_ affiche la légende dans le panneau latéral en mode bureau et mobile<br> **false :** affiche la légende dans une fenêtre de dialogue en mode bureau (permet l'interaction dans la carte) et dans le panneau inférieur en mode mobile |

Le contenu de la légende se met à jour selon l'affichage des couches au zoom actuel de la carte.

# Légende dans le panneau latéral

<img src="https://github.com/infra-geo-ouverte/igo2-quebec/assets/90412486/376b01e6-ab7a-401f-8068-e2d2f8749e2e"  width="600">


# Légende dans la fenêtre de dialogue

<img src="https://github.com/infra-geo-ouverte/igo2-quebec/assets/90412486/be136f50-a127-4827-8954-d327cb6fafba"  width="600">

Selon la configuration générale de la carte, il faut ajuster la hauteur et la longueur de la fenêtre de dialogue.
Il suffit d'utiliser les variables déjà définies dans \src\app\pages\portal\**portal.variables.scss**.
La variable **$map-buttons-height** devrait être ajustée selon la configuration des boutons sélectionnée.
Les fichiers à modifier sont : 
- src\app\pages\portal\**portal.component.scss**
- src\app\pages\menu\menu-pages\map\**map.component.scss**

    ```
    ::ng-deep #legendDialog {
        top: $top-legend-dialog-hasHeader;
        max-height: calc($portal-height-hasFooter-hasHeader - $map-buttons-height);
    }
    ```

## Variables du style de la légende dialogue
| `hasFooter` | `hasHeader` | `hasMenu` | portal.component | map.component |
| --- | --- | --- | --- | --- |
| `true` | `false`  | `false` |top: $top-legend-dialog;<br>max-height: $portal-height-hasFooter; |  |
| `true` | `true`  | `false` | top: $top-legend-dialog-hasHeader;<br>max-height: $portal-height-hasFooter-hasHeader; |  |
| `false` | `true`  | `false` | top: $top-legend-dialog-hasHeader;<br>$portal-height-hasHeader; |  |
| `false` | `false`  | `true` |  | top: $top-legend-dialog-hasMenu;<br>$portal-height-hasMenu; |
| `true` | `false`  | `true` |  | top: $top-legend-dialog-hasMenu;<br>$portal-height-hasFooter-hasMenu; |
| `true` | `true`  | `true` |  | top: $portal-height-hasMenu-hasHeader;<br>$portal-height-hasFooter-hasHeader-hasMenu |

Par exemple, pour une carte qui a un pied de page (footer) sans entête (header) ni menu, dans le fichier portal.complnent.scss uniquement, il faut remplacer le style de **::ng-deep #legendDialog** par :

```
::ng-deep #legendDialog {
        top: $top-legend-dialog;
        max-height: calc($portal-height-hasFooter - $map-buttons-height);
}
```

# Légende HTML
Pour développer une légende HTML il suffit d'insérer la source de votre fichier sous **legendOptions** dans le contexte :<br>
```
{
    "title": "Titre de la couche",
    "id": "1",
    "legendOptions": {
        "html": "<iframe src='assets/legends/legend-layer/legend-layer.html'></iframe>"
}
```

### Modèle de legend-layer.html
```
<link type="text/css" rel="stylesheet" href="../legend-layer.css">
<div class="legend-items">
    <div><img src="classe-1.svg">Classe 1</div>
    <div><img src="classe-1.svg">Classe 2</div>
</div>
```
### Modèle de legend-layer.scss
```
body {
  margin: 0!important;
}

.legend-items {
  flex-wrap: nowrap;
  flex-direction: column;
  width: 100%;
  max-height: 100%;
  display:flex;
  align-content: flex-start;
  align-items: flex-start;
  align-self: flex-start;
}

.legend-items div {
  font: 14px/1.3rem 'Open Sans', sans-serif;
  width: max-content;
  margin-right: 16px;
  line-height: 1.6em;
  vertical-align: middle;
}

.legend-items img {
  width: 16px;
  vertical-align: middle;
  padding: 0 5px 3px 0;
}

::ng-deep .iframe-legend-container {
  width: 100%;
  overflow: hidden;
  height: 100%;
}

::ng-deep .iframe-legend-container iframe {
  width: 100%;
  overflow: hidden;
  height: 100%;
}

::ng-deep .iframe-legend {
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  right: 0;
  width: 100%;
  height: 100%;
  border: none;
}

::ng-deep .layer-legend-list-container {
  display: flex;
  flex-direction: row;
  flex-wrap: nowrap;
}

::ng-deep igo-layer-legend-list .mat-list-item {
  font-size: 1rem;
  height: 1.5rem!important;
}

::ng-deep igo-layer-legend-list .mat-list-item-content {
  align-items: flex-start!important;
}
```