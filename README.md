# Network Nightmare

Jeu sérieux de puzzle sur les réseaux informatiques, développé avec Godot 4. Projet de l'UE **Jeux sérieux** du Master IMAGINE (Université de Montpellier, 2026-2027).

Le joueur conçoit une infrastructure réseau sur une grille : il pose des équipements, les relie par des câbles, puis lance la simulation pour voir si les paquets arrivent aux bons destinataires. En résolvant les puzzles, il découvre le comportement d'un vrai réseau (commutation, diffusion, durée de vie des paquets) par essai-erreur.

**[Jouer dans le navigateur sur itch.io](https://chinkies.itch.io/network-nightmare)** (versions Windows et Linux également disponibles)

## Principe du jeu

Chaque niveau se joue en deux phases :

1. **Conception** : le temps est arrêté. Le joueur place des switchs depuis l'inventaire, les oriente, puis trace les câbles entre les ports des appareils.
2. **Simulation** : les émetteurs envoient leurs paquets, représentés par des formes colorées qui circulent le long des câbles. Le niveau est réussi si tous les objectifs sont atteints. Sinon, le joueur réinitialise la simulation et corrige son réseau.

Les appareils :

- **Émetteur** : envoie une série de paquets destinés à des ordinateurs précis.
- **Ordinateur** : la couleur et le numéro de son écran indiquent les paquets qu'il attend.
- **Switch** : relie plusieurs appareils. Il apprend au fil du trafic sur quel port se trouve chaque destinataire, et diffuse le paquet sur tous ses ports tant qu'il ne le sait pas encore, comme un vrai switch.

Les objectifs combinent plusieurs contraintes : livrer un nombre de paquets à chaque destinataire, limiter les paquets livrés au mauvais endroit, n'en laisser expirer aucun, ne pas dépasser un nombre de switchs ou une durée.

## Fonctionnalités

- Simulation réseau à pas fixe : ports orientés, câbles avec longueur et temps de transit, durée de vie des paquets (TTL), apprentissage et diffusion des switchs
- Grille avec occupation des cellules, caméra déplaçable et zoomable, limitée à la zone du niveau
- Trois modes de conception : édition (placer, déplacer, tourner), câblage (tracé des câbles avec aperçu) et suppression
- Niveaux décrits par des ressources Godot (`.tres`) : grille, appareils imposés, stock d'équipements, objectifs
- Validation des objectifs et écran de fin avec statistiques (paquets livrés, perdus, expirés, temps)
- Menus : accueil, sélection des niveaux, pause, tutoriel et indices
- Vitesse de simulation réglable

## Commandes

| Touche | Action |
|---|---|
| `Z Q S D` (AZERTY) / `W A S D` (QWERTY) ou flèches | Déplacer la caméra |
| Molette | Zoomer |
| `C` | Mode édition |
| `W` | Mode câblage |
| `X` | Mode suppression |
| `A` / `E` | Tourner l'appareil sélectionné |
| `R` | Lancer la simulation |
| `F` | Réinitialiser la simulation |
| `T` | Changer la vitesse de simulation |

## Lancer le projet

Le jeu se joue directement [sur itch.io](https://chinkies.itch.io/network-nightmare). Pour ouvrir le projet :

1. Installer [Godot 4.7](https://godotengine.org/download) (version standard, sans .NET).
2. Ouvrir Godot, cliquer sur **Importer** et sélectionner le fichier `project.godot`.
3. Lancer le jeu avec `F5`.

Les préréglages d'export Windows, Linux et Web sont fournis dans `export_presets.cfg`.

## Structure du projet

```text
.
├── autoload/           Contexte global (niveau en cours)
├── core/               Logique du jeu, indépendante de l'affichage
│   ├── devices/        Émetteur, switch, ordinateur
│   ├── grid/           Grille et occupation des cellules
│   ├── simulation/     Boucle de simulation et validation des objectifs
│   └── resource_definitions/  Format des niveaux, des appareils et des objectifs
├── gameplay_modes/     Modes édition, câblage, suppression et simulation
├── views/              Affichage : appareils, ports, câbles, paquets, grille, caméra
├── ui/                 Menus, inventaire, objectifs, tutoriel, fin de niveau
├── levels/             Scène de jeu commune et définitions des niveaux
└── resources/          Appareils de chaque niveau, formes des paquets, styles
```

Le projet suit une architecture **MVC** :

- **Modèle** (`core/`) : la simulation réseau, sans aucun nœud graphique ;
- **Vue** (`views/`) : l'affichage, qui écoute les signaux émis par le modèle (patron Observer) ;
- **Contrôleur** (`gameplay_modes/`, `ui/`) : les modes de conception, implémentés avec le patron State, et l'interface.

Les niveaux sont **data-driven** : chacun est une ressource (`levels/definitions/`) chargée dans une scène de jeu unique. Les objectifs sont des sous-classes d'une ressource `LevelObjective` commune, évaluées par un même validateur.

## Équipe

- **Jérémy Nicolas** : modèle réseau et simulation (appareils, câbles, paquets, switch), grille, modes de conception (édition, câblage, suppression), affichage des appareils, ports et câbles, validation des objectifs
- **Lucas Paulo** : interface de jeu, menus (accueil, sélection des niveaux, pause, fin de niveau), panneau des objectifs, tutoriel et indices, émetteur, chargement des niveaux, affichage des paquets

Le game design (GDD) et la conception des niveaux ont été réalisés en commun.
