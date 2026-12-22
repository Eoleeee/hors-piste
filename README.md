# Hors-Piste

Jeu de ski en 3D jouable dans le navigateur, seul ou en ligne.

**Jouer :** https://eoleeee.github.io/hors-piste/

## Le domaine

- Grand domaine fermé par des sommets, terrain lissé.
- 8 pistes balisées (vertes, bleues, rouges, noires) avec jalons, lignes de damage et panneaux.
- Remontées : 1 téléphérique, 3 télésièges, 2 téléskis.
- 3 villages de chalets, avec habitants, feu de camp et sapin décoré. Des skieurs descendent les pistes.
- 4 lacs : 2 gelés (trous de pêche), 2 en eau libre (pontons, poissons visibles).
- Cycle jour / nuit et météo partagés entre joueurs.
- Défis : 3 slaloms chronométrés (portes rouges et bleues, +3 s par porte manquée) et 24 flocons d'or cachés.

## Commandes

| Touche | Action |
|---|---|
| ← → | Tourner, et tourner sur soi en l'air |
| ↓ | Freiner ; frontflip en l'air |
| ↑ | Pousser sur les bâtons ; backflip en l'air |
| Espace | Sauter ; lâcher la perche du téléski |
| Maj | Grab en l'air |
| F | Pêcher près d'un ponton ou d'un trou dans la glace |
| M | Plan des pistes et téléportation |
| Clic droit + souris | Regarder autour ; molette pour zoomer |
| C | Vue subjective (dans la peau du skieur) / vue extérieure |
| V | Changer d'engin à l'arrêt : skis, snowboard, luge, trottinette des neiges, motoneige, moto |
| ↑ / ↓ (motoneige, moto) | Accélérer / freiner |
| F9 ou Ctrl+K | Panneau admin |
| Échap | Pause |

## Panneau admin

F9 ou Ctrl+K : heure, météo, vitesse du jeu, invincible, vol libre, compteur d'images, téléportation, remise à zéro. Une fois le panneau utilisé, les descentes de la session ne vont plus au classement. Le panneau n'est pas protégé : n'importe qui qui connaît le raccourci peut l'ouvrir.

## En ligne

Choisis un pseudo, puis « Piste publique » ou un code de piste privée. Les positions et le classement passent par le serveur MQTT public et gratuit de HiveMQ : n'y mets rien de personnel, et n'importe qui peut écrire dans le classement.

Un seul fichier : `index.html`. Three.js r128 est chargé depuis cdnjs. Les sons et la musique sont générés dans le navigateur.

## Nouveautés
- **Snowpark** (TP « Snowpark ») : tremplins alignés et 4 rails à grinder.
- **Refuge du Pic** en haut du téléphérique : terrasse, parasols, skieurs attablés.
- **Faune** : chamois, lièvres, vols d'oiseaux.
- **18 succès** dans l'onglet Défis.
- **H** : cache l'interface (photos).
- **Fantôme de slalom** : ton meilleur passage est rejoué en skieur translucide.
- **Feux d'artifice** la nuit près des villages (par beau temps).
- **Bonshommes de neige** dans les villages : fonce dedans pour les dégommer.
- **Traîneau du Père Noël** : la nuit, il tourne au-dessus des villages, grelots compris.
- **O** : enregistre une photo du jeu (PNG).
- **Parapente** (G) : décolle avec de l'élan, les pentes face au vent te portent.
- **Radars** sur La Directe, Le Mur et La Grande Descente, avec record.
- 25 succès au total.
- **Post-traitement** (qualité haute) : anticrénelage, netteté locale, ombres bleutées, halo la nuit, flou de vitesse, vignette, grain.

## Mise à jour : glisse et monde
- **Grabs** (Maj ou E + direction) : Indy/Mute, Nose, Tail, Melon/Japan, Stalefish/Safety.
- **Réceptions** plus tolérantes ; en arrière, on retombe en **switch** (bonus). 180°, 540°… comptent.
- **Grinds** : rail coudé, arc-en-ciel, box large, troncs couchés au bord des pistes ; 50-50, boardslide (tourner sur le rail), press (grab sur le rail).
- **Portée de vue** plus grande (terrain lointain simplifié).
- **6 essences d'arbres** : sapin, épicéa, pin arolle, mélèze, bouleau, petit sapin pris dans la neige.
- **Relief plus naturel** : sommets irréguliers, couloirs, congères.
- **Neige** : croûtée (ça secoue) et lourde en plus de damée, poudreuse et glace ; on s'enfonce en poudreuse à basse vitesse.
- **Poissons modélisés** par espèce, et la prise s'affiche dans tes mains.
- **7 météos** : grand beau, voilé, brouillard, neige, gros flocons, tempête (rafales), grand froid (poudre de diamant).
- **Sons de neige** refaits : souffle, chuintement et crissements selon la neige.
- **Caméra à l’épaule** (par défaut) : clic pour verrouiller la souris, elle tourne la caméra librement, Échap pour libérer ; C : plongeante / subjective.
- **Aurores boréales** les nuits claires (au nord), **étoiles filantes**.
- **Big Air** : tremplin géant sur La Grande Descente (TP « Big Air »), distance et record.

## Grande mise à jour visuelle et sonore
- **Modèles refaits** : skieurs et habitants, chalets en rondins, arbres, rochers, chamois, télésièges, téléphérique, moto et motoneige.
- **Villages** : église à clocher, marché de Noël, guirlandes, râteliers à skis, feux animés.
- **Rendu** : relief fin de la neige, damage, roche stratifiée, nuages, lune, ombres de nuages, reflets, eau des lacs, traces creusées, nuages de poudre, lampe frontale la nuit.
- **Sons** : musique générée qui suit l'heure, la météo et la vitesse ; moteurs ; remontées ; cloches ; oiseaux et chouette ; arbres frôlés.
- **Avalanches** en hors-piste raide dans la poudreuse.
- **Deuxième passe sur les modèles** : moto, motoneige, planche, luge, trottinette, traîneau et rennes, lièvres, oiseaux, bonshommes, pontons et barques, camps de pêche, terrasse du refuge, gares, pylônes, panneaux, portes de slalom, parapente ; grain du bois et du tissu ; habitants plus variés (enfants, chapkas).
