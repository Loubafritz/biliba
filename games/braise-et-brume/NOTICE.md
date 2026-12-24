# Braise et Brume : notice d'utilisation

Un donjon en blocs : tu es une petite lampe qui traverse la brume pour rallumer les lampadaires des îles, puis ramener la lumière au Refuge.

## Lancer le jeu

- Depuis Biliba : ouvre le menu et clique sur **Braise et Brume**.
- Seul, sans Biliba : ouvre `games/braise-et-brume/index.html` dans un navigateur récent (Chrome, Edge, Firefox).
- Le jeu marche mieux sur ordinateur. Sur téléphone, les boutons à l'écran apparaissent.

## Commandes

| Action | Clavier | Manette |
| --- | --- | --- |
| Bouger | **ZQSD** ou flèches | stick gauche |
| Frapper | **clic gauche** ou **J** | X |
| Braise (lancer) | **clic droit** ou **K** (garder appuyé = grosse braise) | Y |
| Sauter | **espace** (puis clic pour plonger) | A |
| Glisser | **Maj** ou **C** | B |
| Pouvoirs | **1**, **2**, **3** (Éclosion, Lucioles, Phare) | |
| Changer d'arme | **R** | |
| Huile (soin) | **F** | |
| Parler, interagir | **E** | |
| Sac et équipement | **I** ou **Tab** | |
| Porter le meilleur objet ramassé | **T** | |
| Carte | **M** | |
| Pause | **Échap** | |

Les commandes s'affichent aussi en bas de l'écran pendant la partie.

## Comment on joue

1. Au début, suis la flèche jusqu'au premier portail, puis rallume les lampadaires de l'île.
2. Une fois l'île rallumée, un passage s'ouvre vers le gardien. Chaque gardien a une jauge de **point faible** : remplis-la pour le faire vaciller.
3. Tu gagnes des braises, du butin et de la cire. La cire sert à construire au Refuge.
4. Une île vaincue reste ouverte : tu peux y revenir, et tu y trouves de nouveaux objets.
5. Le gardien final se gagne après les quatre éclats du phare.

Astuce : une esquive parfaite (glisser juste avant un coup) ralentit les ennemis, et ta prochaine frappe fait plus de dégâts.

Repères à l'écran :
- **Glissade** brille quand elle est prête ; **Éclosion**, **Lucioles** et le Phare brillent quand tu as assez de flamme pour les lancer.
- Un voile rouge sur les bords signale un gros coup (au moins 18 % de ta vie).
- Un repère doré sous l'ennemi le plus proche (boss compris) montre ta cible.
- Frapper un ennemi **étourdi** fait 50 % de dégâts en plus (« Coup de grâce ! »).

## Sauvegarde et réglages

- La progression est sauvegardée **dans le navigateur** (localStorage) : elle reste sur cet appareil et ce navigateur.
- Paramètres (bouton « Paramètres » du menu) : volume, musique, secousses de l'écran, qualité graphique, taille du texte, cinématiques.
- **Effacer ma progression** : bouton en bas du menu. Action irréversible.

## Multijoueur

- Le bouton **Multijoueur** du menu permet de jouer à deux sur le même écran, ou en ligne avec un code de salon.
- Le mode en ligne passe par une connexion directe entre les deux navigateurs. Il faut que l'un des deux puisse recevoir la connexion de l'autre.

## Pour les problèmes

- **Écran noir ou jeu qui ne répond pas** : rafraîchis la page (F5). Ta progression est gardée.
- **Son absent** : clique une fois dans la fenêtre (les navigateurs bloquent le son avant un clic).
- **Ralentissements** : baisse la qualité graphique dans les Paramètres.
- **Bouton « ← Retour à Biliba »** : sur la page du menu, il ramène au hub. Il ne fait rien quand le jeu est ouvert seul.

## Crédits

Jeu original : *Braise et Brume*. Musique et sons générés en direct dans le navigateur (WebAudio). Rendu 3D avec three.js.
