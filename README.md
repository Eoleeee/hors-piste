# Hors-Piste

Jeu de ski en 3D vu de dessus, jouable dans le navigateur.

**Jouer :** ouvre la page GitHub Pages de ce dépôt.

## Commandes

| Touche | Action |
|---|---|
| ← → ou A D | Tourner, et tourner sur soi en l'air |
| ↓ ou S | Freiner en chasse-neige |
| Espace | Sauter, ou lâcher la perche du téléski |
| M | Plan des pistes et téléportation |
| Échap | Pause |
| Souris / doigt | Maintenir et glisser pour diriger |

## Contenu

- Île gelée en monde ouvert : grand pic central, massifs, forêts, lacs et rivières gelés, falaises, mer et icebergs.
- 6 téléskis, tremplins dans le sens de la pente.
- Neige damée, poudreuse et glace, avec traces et gerbes de neige.
- Plan de l'île en 3D avec téléportation.
- Shaders : neige scintillante, glace fissurée qui reflète le ciel, mer animée avec reflets du soleil, ciel.

Mode en ligne : choisis un pseudo, puis « Piste publique » ou un code de piste privée à partager. Les positions et le classement passent par le serveur MQTT public et gratuit de HiveMQ : n'y mets rien de personnel, et n'importe qui peut écrire dans le classement.

Un seul fichier : `index.html`. Three.js r128 est chargé depuis cdnjs.
