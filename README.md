# moodle-css

Optimisation CSS pour les cours Moodle, à utiliser avec le bloc **UI Custom CSS**. Ces feuilles de style améliorent le confort d'affichage d'un cours sans toucher au thème du site.

Deux socles, un par format de cours :

| Fichier | Format de cours | Largeur par défaut |
|---|---|---|
| `socle-tuiles.css` | Tuiles | 1100 px |
| `socle-classique.css` | Classique (sections empilées) | 960 px |

## Ce que fait un socle

- Limite la largeur du cours et des textes, pour des lignes lisibles.
- Hiérarchise les titres : cours, section, sous-section, activité.
- Numérote les titres de bloc avec une pastille (`<p class="titre-bloc">Titre</p>`).
- Socle Tuiles : présente un lien en « chip », boîte bordée avec un petit carré de couleur (`<a class="chip-ressource" href="…">Texte</a>`, couleur du carré réglable avec `--chip-carre`).
- Adoucit les couleurs du texte et resserre les espacements.
- Remplace les icônes d'activité colorées par des icônes au trait gris.
- Socle Tuiles : donne un curseur aux tests dont le nom commence par « QGIS » ou « Activité » ; les autres tests gardent la liste cochée.
- Adapte les titres et les sous-sections sur téléphone.

## Utilisation

Dans le bloc UI Custom CSS du cours, appeler le socle en première ligne, puis redéfinir ses réglages :

```css
@import url("https://wilcar.github.io/moodle-css/socle-tuiles.css");

:root{
  --cours-accent:#0d7479;        /* couleur d'accent du cours */
  --cours-accent-texte:#1f5a5e;  /* même teinte, plus foncée, pour le texte */
  --largeur-cours:1100px;        /* largeur maximale du cours */
}
```

Les autres réglages (tailles et graisse des titres) sont listés en tête de chaque fichier, dans la partie 0.

## Remarques

- Les sélecteurs ont été mis au point sur Moodle 4.5 avec le thème Boost. Sur une autre version ou un autre thème, vérifier le rendu.
- La version Tuiles reprend pour l'instant le socle classique avec une largeur plus grande. Les réglages propres aux tuiles viendront ensuite.

Auteur : Wilfrid Cariou, Nantes Université.
