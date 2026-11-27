# Lecteur Photos D'Labox pour Chromecast

Page affichée par un Chromecast (ou un téléviseur Google Cast) quand l'application **Photos D'Labox** y diffuse des photos et des vidéos.
C'est un « Custom Web Receiver » construit sur le Cast Application Framework de Google.

Adresse publiée : <https://dlabox.github.io/cast/>

## Ce que fait cette page

- Elle affiche les photos et les vidéos que le téléphone lui indique, avec une transition, une rotation, la date et le lieu.
- Les fichiers vont du téléphone ou de la Freebox vers le Chromecast, sur le réseau de la maison. Ils ne passent pas par ce site.

## Ce qu'elle ne fait pas

- Aucun traceur, aucune statistique, aucun cookie, aucun stockage, aucun envoi de données.
- Un seul script extérieur : le Cast Application Framework de Google (`www.gstatic.com`), obligatoire pour tout lecteur Chromecast.
- La police Inter est fournie avec la page (licence SIL Open Font License 1.1, `fonts/LICENSE-Inter.txt`) : rien n'est demandé à un service de polices.

## Fichiers

- `index.html`, `receiver.css`, `receiver.js` : le lecteur.
- `logo.png` : le logo affiché à l'attente.
- `fonts/` : la police Inter et sa licence.

## Messages reçus du téléphone

Canal `urn:x-cast:fr.dlabox.photos`, objets JSON :

| `type` | Rôle |
|---|---|
| `photo` | afficher une photo (`url`, `transition`, `ms`, `hold`, `kb`, `turns`, `date`, `place`, `info`, `next`) |
| `rotate` | tourner la photo ou la vidéo affichée (`turns` : quarts de tour) |
| `info` | montrer ou masquer la date et le lieu (`show`) |
| `preload` | charger d'avance une photo (`url`) |
| `clear` | revenir à l'écran d'attente |
| `hello` | le lecteur répond `ready` avec sa version |
| `music` | réservé à une musique de fond (plus tard) ; ignoré |

Les vidéos arrivent par la demande de lecture ordinaire de Google Cast (`LOAD`), avec `customData.dlabox` (`turns`, `date`, `place`, `info`).

La copie de référence de ces fichiers est dans le dépôt de l'application (dossier `cast-receiver/`).
