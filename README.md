<div align="center">

<img src="images/icone.png" width="112" alt="Logo de Mudin">

# Mudin

Un beau lecteur Windows pour suivre Apple Music, Spotify et Deezer.

[![Windows 10 et 11](https://img.shields.io/badge/Windows-10_et_11-8A3FE0?labelColor=121622)](#installer)

[Télécharger](#télécharger) · [Fonctions](#fonctions) · [Installer](#installer) · [Mises à jour](#mises-à-jour) · [Raccourcis](#raccourcis) · [Neuf lecteurs](#neuf-lecteurs) · [Vie privée](#vie-privée)

<img src="images/banniere.png" alt="Mudin en plein écran sur SICKO MODE de Travis Scott : le clip, l'heure, les albums et la barre de lecture">

## Télécharger

<a href="https://github.com/ItsSkyread/Mudin-App/releases/latest/download/Mudin.exe"><img src="images/telecharger.svg" height="60" alt="Télécharger Mudin"></a>

*Windows 10 ou 11, avec Apple Music, Spotify ou Deezer.*<br>
[Toutes les versions](https://github.com/ItsSkyread/Mudin-App/releases)

</div>

## Fonctions

- **Fenêtre ou bureau** : une vraie fenêtre, le plein écran, ou le lecteur posé sur le bureau.
- **Vraie file d'attente** : avec Apple Music, les 20 prochains titres environ, en playlist ou non. Un clic passe au titre choisi.
- **Un clic, un titre** : la file d'attente, les albums et la recherche lancent le titre dans l'application. Un clic sur la barre de lecture ou sur une ligne de paroles y saute.
- **Favoris et playlists** : « Chercher » montre ceux d'Apple Music, sans connexion, et ceux de Spotify après une connexion, même avec un compte gratuit.
- **Page artiste** : biographie, titres les plus écoutés, albums et artistes proches.
- **Tout est nommé** : chaque bouton porte son nom et s'explique au survol.
- **Clips** : des extraits de clips de l'artiste derrière le lecteur, ou en fond d'écran.
- **Paroles** : synchronisées, avec trois animations : Collage, Karaoké et Net.
- **Lumière** : les bords de l'écran suivent le son.
- **Lune** : sur le bureau, un clic cache les icônes et la barre Windows.

| Paroles | Choix du style |
| :---: | :---: |
| <img src="images/paroles.jpg" alt="Les paroles en Collage à côté de la pochette"> | <img src="images/choix.jpg" alt="Le panneau qui propose les neuf styles"> |

## Installer

1. [Télécharger `Mudin.exe`](https://github.com/ItsSkyread/Mudin-App/releases/latest/download/Mudin.exe).
2. Double-cliquer dessus. Rien d'autre à installer sur Windows 11.
3. Lancer un morceau dans Apple Music, Spotify ou Deezer (l'application, pas le site).

> [!NOTE]
> Windows peut afficher un avertissement, car le fichier n'est pas signé. Cliquer alors sur « Informations complémentaires », puis « Exécuter quand même ». Sur Windows 10, il faut parfois ajouter [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/).

## Mises à jour

Mudin cherche tout seul les nouvelles versions, les télécharge, les vérifie, puis les installe à l'ouverture suivante. Pour ne pas attendre : Réglages, puis « Installer maintenant ». Les mises à jour automatiques peuvent se couper au même endroit.

## Raccourcis

| Touches | Effet |
| --- | --- |
| <kbd>Ctrl</kbd> <kbd>Alt</kbd> <kbd>M</kbd> | Passer de la fenêtre au bureau, et inversement |
| <kbd>F11</kbd> | Plein écran |
| <kbd>Espace</kbd> | Lecture ou pause |
| <kbd>←</kbd> <kbd>→</kbd> | Reculer ou avancer de 5 secondes |
| <kbd>Échap</kbd> | Quitter le plein écran |

## Neuf lecteurs

Neuf façons de montrer ta musique. Un bouton suffit pour changer.

| Albums | Arc | Pearl |
| :---: | :---: | :---: |
| <img src="images/albums.jpg" alt="Style Albums, avec Travis Scott"> | <img src="images/arc.jpg" alt="Style Arc, avec The Weeknd"> | <img src="images/pearl.jpg" alt="Style Pearl, avec Kendrick Lamar"> |
| **Dial** | **Studio** | **Spotlight** |
| <img src="images/dial.jpg" alt="Style Dial, avec Drake"> | <img src="images/studio.jpg" alt="Style Studio, avec Tyler, The Creator"> | <img src="images/spotlight.jpg" alt="Style Spotlight, avec Post Malone"> |
| **Vision** | **Tile** | **Showcase** |
| <img src="images/vision.jpg" alt="Style Vision, avec SDM"> | <img src="images/tile.jpg" alt="Style Tile, avec Travis Scott"> | <img src="images/showcase.jpg" alt="Style Showcase, avec Future"> |

## Vie privée

Pas de compte à créer. Les favoris et les playlists d'Apple Music sont lus sur ton PC, sans être envoyés. Se connecter à Spotify est un choix : la connexion se fait sur le site de Spotify et Mudin ne lit pas le mot de passe. Il lit seulement les listes affichées, et les garde chiffrées sur ton PC. Les recherches sont envoyées aux catalogues publics d’Apple et de Deezer, et un titre à lancer peut être cherché sur les sites de Spotify et d’Apple Music, et la biographie vient de Wikipédia. « Site complet » ouvre les vrais sites, et ta connexion reste dans cette fenêtre. Le titre et l'artiste en cours sont envoyés à la recherche d'iTunes, pour les albums et les clips, et à [LRCLIB](https://lrclib.net), pour les paroles. Un titre cliqué pendant que Spotify joue est aussi envoyé à [ListenBrainz](https://listenbrainz.org), pour trouver son lien Spotify. Mudin demande aussi à GitHub s'il existe une nouvelle version. Les réglages restent dans `%APPDATA%\Mudin Restart` et le journal dans `%LOCALAPPDATA%\Mudin Restart`.

## Crédits

Style inspiré d'[iBaila](https://yomilly.com/ibaila). Polices Inter, Saira Stencil One et Reenie Beanie, sous licence SIL OFL. Captures prises dans Mudin. Les clips et les pochettes appartiennent à leurs artistes et à leurs maisons de disques.
