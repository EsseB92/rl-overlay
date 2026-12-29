# RL Overlay

Rangs, MMR et statistiques de tous les joueurs de ta partie Rocket League, affichés par-dessus le jeu. Gratuit, pour Windows 10 (version 2004 ou plus récente) et Windows 11, en 64 bits.

**[Télécharger RlOverlay.exe](https://github.com/EsseB92/rl-overlay/releases/latest/download/RlOverlay.exe)**

## Installer

1. Place `RlOverlay.exe` dans le dossier de ton choix et lance-le. Il n'y a rien d'autre à installer. Il n'est pas signé : si Windows affiche un avertissement, clique sur « Informations complémentaires », puis « Exécuter quand même ».
2. Dans la page de réglages, choisis la touche qui affiche les scores dans ton jeu. Au départ, c'est Y.
3. Dans les options vidéo du jeu, choisis « Sans bordure ». En plein écran, le jeu cache les panneaux.
4. Redémarre Rocket League s'il était ouvert.

## Utiliser

| Touche | Effet |
|---|---|
| Ta touche (Y au départ) | Maintenir pour afficher les panneaux pendant une partie |
| F1 | Ouvrir ou fermer la page de réglages : touches, panneaux à afficher, mise à jour |
| F2 | Désactiver ou réactiver les panneaux |
| F3 | Fonds transparents ou opaques |
| Ctrl + F9 | Garder les panneaux affichés |
| Ctrl + F10 | Déplacer les panneaux à la souris, puis les fixer |

Le bilan des victoires et défaites se voit aussi à l'accueil du jeu, en entraînement et sur l'écran de fin de partie. Il compte aussi tes tirs sur la barre. Tous les réglages sont retenus d'un lancement à l'autre.

## Ce que fait le programme

- Il lit les informations officielles que le jeu donne sur ton PC (Stats API). Il ne modifie pas le jeu et n'y injecte rien. Il change un seul réglage, dans `TAStatsAPI.ini`, et garde l'original à côté.
- Pour trouver les rangs, il envoie les identifiants des joueurs de la partie au service `collect.gitato.net`, qui appartient à l'auteur de [rl-rank-overlay](https://github.com/HilsenFar/rl-rank-overlay). Si tu saisis une clé Ballchasing, il interroge aussi ballchasing.com.
- Pour placer le ping, il capture une petite zone de l'écran. L'image reste en mémoire et n'est envoyée nulle part.
- Il demande à GitHub s'il existe une version plus récente. Il ne l'installe que si tu cliques.
- Il range ses fichiers dans `%LOCALAPPDATA%\RlOverlay` (environ 100 Mo). Pour le désinstaller, quitte-le, puis efface ce dossier et `RlOverlay.exe`.

## Licences

Usage non commercial seulement. Les éléments d'autres auteurs et leurs licences sont dans [LICENCES.txt](LICENCES.txt).

Outil non officiel, sans lien avec Epic Games ni Psyonix.
