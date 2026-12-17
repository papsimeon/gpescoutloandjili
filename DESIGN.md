# Fichier de design – Site du Groupe Scout de Loandjili

## Identité
- Nom : Groupe Scout de Loandjili (GSL), Éclaireurs Unionistes du Congo, Province du Littoral
- Devise : « Sois prêt » · Slogan : « Ensemble pour un monde meilleur »
- Logos : `img/logo-gsl.png` (rond vert, à gauche) · `img/soit-pret.png` (écusson, à droite) · `img/logo-30-ans.jpg` (30e anniversaire)

## Couleurs
| Rôle | Nom | Code |
|---|---|---|
| Principale | Bleu marine | #0a2468 |
| Fond foncé (pied de page) | Bleu nuit | #07194d |
| Secondaire | Vert scout | #0f7a3a / #109a3a |
| Accent | Or | #d8b24a |
| Fond de page | Crème | #fbf7ea |
| Cartes | Blanc | #ffffff |
| Texte | Encre | #14213d |
| Texte secondaire | Gris bleuté | #55607a |
| Rouge de l’écusson (réserve) | Rouge | #d62828 |

## Typographie
- Titres : **Montserrat** (700 à 900)
- Texte : **Source Sans 3** (400, 600, 700), 18 px, interligne 1,65
- Petits titres : majuscules, espacement 0,16 em, en vert

## Mise en page
- Largeur maximale 1120 px, marges 16 px minimum
- Accueil : logo vert à gauche, texte au centre, écusson « Sois prêt » à droite. Sur téléphone : texte en haut, puis les deux logos côte à côte
- Sections en alternance crème / blanc, séparées par de grands espaces (84 px)
- Un trait doré de 64 px sous chaque titre de section
- Bandeau vert sous l’en-tête d’accueil

## Sections de l’accueil
1. Accueil · 2. Qui sommes-nous · 3. Notre histoire (frise 1996 – 2026) · 4. Notre mission (5 points numérotés) · 5. Nos valeurs (7 pastilles) · 6. Nos activités (6 cartes avec icône) · 7. Bandeau 30e anniversaire · Pied de page

## Page Galerie du 30e anniversaire
Catalogue en colonnes, filtres par catégorie (Affiches, Attestations, Diaspora, Photos), agrandissement au clic, fermeture avec la touche Échap.

## Ajouter des photos
1. Copier la photo dans `img/30e/` (ex. `camp-01.jpg`, 1600 px de large au maximum) et une version réduite `camp-01-mini.jpg` (640 px)
2. Ajouter une ligne dans `js/photos.js` : `{file:"camp-01",cat:"Photos",title:"Veillée du camp"},`

## Accessibilité
Contrastes élevés, textes alternatifs sur les images, navigation au clavier, animations réduites si le téléphone le demande.
