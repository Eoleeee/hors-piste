# Hors-Piste

Jeu de ski en 3D vu de dessus, jouable dans le navigateur.

**Jouer :** ouvre la page GitHub Pages de ce dépôt.

## Commandes

| Touche | Action |
|---|---|
| ← → ou A D | Tourner, et tourner sur soi en l'air |
| ↑ ou W | Pousser sur les bâtons ; backflip en l'air |
| Maj ou E | Grab en l'air |
| Clic droit + souris | Regarder autour ; molette pour zoomer |
| ↓ ou S | Freiner en chasse-neige ; frontflip en l'air |
| Espace | Sauter, ou lâcher la perche du téléski |
| M | Plan des pistes et téléportation |
| Échap | Pause |
| Souris / doigt | Maintenir et glisser pour diriger |

## Contenu

- Île gelée en monde ouvert : grand pic central, massifs, forêts, lacs et rivières gelés, falaises, mer et icebergs.
- 6 téléskis, tremplins dans le sens de la pente.
- 4 biomes : forêt de sapins, mélèzes dorés, toundra glacée, village aux chalets éclairés.
- Cycle jour / nuit (aube, journée, coucher de soleil, nuit avec étoiles et aurores) et météo (grand beau, neige, tempête), partagés entre joueurs.
- Figures : rotations, backflips, frontflips, grabs et combos.
- Sons et musique douce générés dans le navigateur, réglables dans le menu.
- Neige damée, poudreuse et glace, avec traces et gerbes de neige.
- Plan de l'île en 3D avec téléportation.
- Shaders : neige scintillante, glace fissurée qui reflète le ciel, mer animée avec reflets du soleil, ciel.

Mode en ligne : choisis un pseudo, puis « Piste publique » ou un code de piste privée à partager. Les positions et le classement passent par le serveur MQTT public et gratuit de HiveMQ : n'y mets rien de personnel, et n'importe qui peut écrire dans le classement.

Un seul fichier : `index.html`. Three.js r128 est chargé depuis cdnjs.
