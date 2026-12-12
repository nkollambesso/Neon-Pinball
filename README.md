# Néon Pinball

Jeu de pinball mobile (HTML5 Canvas). Graphismes dessinés en code ; sons : les 60 bandes WAV du paquet PINBALL.zip.

## Lancer
Servir le dossier en http (`python -m http.server 8000`) puis ouvrir la page dans Safari ou Chrome. Ouvrir index.html directement marche aussi sur ordinateur.

## Nouveautés
- Porte automatique : une fois la bille sortie du couloir de lancement, il se referme (trait rouge) jusqu'à la bille suivante.
- 3 passages circulaires « x2 » : la bille qui y passe double les points pendant 8 secondes (TURBO).
- Triangles éloignés des murs ; murs courbes ; rendu en relief (ombres, reflets, lumières).

- Plateau plus varié : trou noir central (capture 1 s puis éjection, +500), banc de 3 cibles à gauche (+200 chacune, +1000 si les 3), comète mobile en haut (+300), toupie à droite (points à chaque tour).
- Inspiration : la variété des éléments d'un pinball classique ; tous les dessins sont originaux.

- Plateau agrandi (60 px de plus au-dessus des palettes), bille un peu plus petite, palettes plus longues, gros triangles remplacés par de petits kickers placés plus haut.

- 5 plateaux (bouton « Plateau n » dans le menu ou après une partie) : dispositions différentes, trou noir à un endroit différent, galaxie violette, verte, rouge, bleue ou dorée.
- Trou noir : mot « BLACK HOLE! », vortex qui tourne, bille aspirée puis éjectée avec une onde de choc.
- Encouragements (SUPER!, GREAT!, WOW!...) à chaque multiplicateur : passages x2, couloirs, banc de cibles.

## Commandes
Moitié gauche / droite de l'écran = palettes. Maintenir « Lancer » (bas droite) puis relâcher = lancement. Boutons : Pause, Secouer (TILT après 4 secousses), Son. Clavier : flèches ou Z/M, Espace, N, P.

## Affectation des sons (analyse automatique : durée et tonalité, sans écoute)
Pour changer l'affectation, modifier la constante SONS au début du script de index.html.

| Événement | Fichiers |
|---|---|
| flip (palette actionnée) | sound34.wav, sound16.wav, sound104.wav |
| sling (kicker (triangle) et secousse) | sound131.wav, sound111.wav, sound112.wav |
| bump (planète (bumper)) | sound8.wav, sound12.wav, sound105.wav, sound6.wav, sound19.wav, sound5.wav |
| moon (lune (petit bumper)) | sound49.wav, sound18.wav, sound49d.wav, sound17.wav, sound58.wav, sound14.wav |
| lane (couloir allumé) | sound53.wav, sound29.wav, sound45.wav, sound21.wav, sound26.wav, sound108.wav |
| launch (lancement) | sound999.wav, sound528.wav, sound22.wav, sound20.wav, sound28.wav, sound13.wav |
| bonus (multiplicateur gagné) | sound35.wav, sound38.wav, sound55.wav, sound4.wav, sound50.wav, sound24.wav |
| lost (bille perdue) | sound240.wav, sound9.wav, sound65.wav, sound54.wav, sound136.wav |
| tilt (TILT) | sound713.wav, sound243.wav, sound27.wav |
| over (fin de partie) | sound827.wav, sound1.wav, sound7.wav, sound30.wav, sound181.wav, sound25.wav, sound3.wav, sound42.wav |
| start (début de partie) | sound36.wav, sound43.wav, sound39.wav, sound68.wav, sound563.wav, sound560.wav, sound57.wav, sound735.wav |

Les sons sont des creations originale de BITOUMOU MENDOMO FRED-YVAN
