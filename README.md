# le-fournil-de-kerleau.github.io

## Invariants entre les pages

Ce qui est écrit ici est identique dans index, atelier, photos et recettes.
Si une page s'en écarte, c'est une erreur, pas un choix. Seuls le titre et la description changent d'une page à l'autre.

### 1. Le head

| Élément | Valeur |
| --- | --- |
| Encodage | UTF-8 |
| Viewport | width=device-width, initial-scale=1.0 |
| Robots | noindex, nofollow |
| Theme-color | #F2E8CF |
| Favicon | assets/le-fournil-de-kerleau-logo.svg |
| Police | Source Code Pro, Google Fonts, 2 preconnect |
| CSS | Dans un <style> propre à la page |

### 2. Les variables

| Variable | Valeur | Usage |
| --- | --- | --- |
| --fond | #F2E8CF | Fond de page |
| --encre | #000 | Texte, traits, bordures |
| --petit | 12px | Petit écart, padding des champs |
| --espace | 24px | Écart dans une section |
| --section | 48px | Écart entre sections |

### 3. La base

| Élément | Règle |
| --- | --- |
| Remise à zéro | margin 0, padding 0, box-sizing border-box |
| Texte | 13px, interligne 1.6, Source Code Pro |
| h1, h2, h3 | même taille que le texte |
| Liens | couleur héritée, jamais soulignés |
| Sélection de texte | inversée, encre sur fond |
| Focus clavier | contour 2px encre, décalé de 2px |
| Angles | droits partout, aucun arrondi |

### 4. La mise en page

| Élément | Règle |
| --- | --- |
| main | 550px maximum, collé à gauche |
| Paragraphes et légendes | 400px maximum |
| Indentation | Tous les p indentés de --espace, légendes aussi |
| Marges latérales | 20px partout |
| Sections | Grille, écart --espace |
| Entre sections | Écart --section |
| Trait de titre | 1px encre, --petit au-dessus du titre, largeur 100% de la section |

### 5. L'impression

| Élément | Règle |
| --- | --- |
| Couleur | Fond blanc |
| main | sans marge, sans largeur maximum |

## Variants entre les pages

Ces différences sont voulues. Ne pas les "corriger".

| Différence | Index | Pages minimalistes |
| --- | --- | --- |
| Titre h1 | Oui | Atelier et recettes : oui, Photos : non |
| Trait sur le h1 | Oui | Non |
| Trait sur les h2 | Oui | Oui |
| Haut du main | 170px, place du logo | --section |
| Logo, footer, bloc commande | Oui | Non |
| Champs et boutons | Non | Atelier et recettes |