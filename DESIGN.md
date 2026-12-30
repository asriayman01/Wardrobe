# DESIGN.md — Tenue du jour

Ce fichier fait loi pour chaque écran. Si une règle manque, reste sobre et demande.

## 1. Genre : Quiet, avec deux emprunts

- **Quiet** pour l'ensemble. Une penderie est une collection de photos : l'interface s'efface pour que les vêtements soient les seules couleurs à l'écran.
- **Data (léger)** : chaque pièce affiche combien de fois elle a été portée (« porté 4 fois »). C'est utile au choix quotidien et ça donne du caractère sans graphique.
- **Voix de styliste** (texte seulement) : le caractère passe par les mots, pas par une mascotte.

Pourquoi pas les autres : **Loud** rivaliserait avec les vêtements. **Character** et **Atmosphere** demandent des illustrations ou des fonds immersifs qu'on ne peut pas produire proprement, et qui tombent vite dans le look générique.

## 2. Système

### Couleurs

| Rôle | Clair | Sombre |
|---|---|---|
| Fond | `#F4F4F1` (papier froid) | `#0E0E10` |
| Surface | `#FFFFFF` | `#18181C` |
| Bordure | `#E2E2DC` | `#2A2A30` |
| Texte | `#17171A` | `#F2F2EF` |
| Texte secondaire | `#6B6B70` | `#9A9AA2` |
| **Principale** (boutons, sélection) | `#17171A` graphite | `#F2F2EF` |
| **Accent** (état porté, planification) | `#2E4B6E` bleu denim | `#8FB2D9` |
| Erreur | `#B42318` | `#F97066` |
| Succès | `#2F6B3F` | `#6CC38A` |

- Un seul accent, jamais sur une grande surface.
- Pas de dégradé, pas d'ombre colorée, pas de fond crème par défaut.

### Typographie

- **Titres** : Newsreader 500 (serif éditoriale, sobre).
- **Interface et texte** : Hanken Grotesk 400 / 500 / 600.
- **Échelle** (en sp) : 12 · 14 · 16 · 20 · 28 · 40.
  - Titre d'écran : 28, Newsreader.
  - Titre de section : 20, Newsreader.
  - Corps : 16. Secondaire : 14.
  - Étiquette de zone : 12, majuscules, interlettrage 0,06 em. Réservée aux en-têtes de zone.
- Compteurs et dates : chiffres tabulaires.

### Espacements

- Base 4 : **4 · 8 · 12 · 16 · 24 · 32 · 48**.
- Marge d'écran 20. Écart entre cartes 12. Cible tactile minimale 44.

### Arrondis

- **8** : compteurs et petites étiquettes.
- **14** : cartes et photos de pièces.
- **22** : feuilles du bas.
- **Pilule** : seulement pour les filtres.

### Ombres et bordures

- Les cartes n'ont pas d'ombre : une bordure de 1 px suffit.
- Ombre seulement sur les feuilles et le bouton flottant : `0 8 24` à 12 % de noir.

### Photos

- Ratio 3:4, `object-fit: cover`, fond neutre.
- Aucun filtre couleur sur une photo.
- Pièce au lavage : grisée à 60 % d'opacité, étiquette « Au lavage ».

### Animations

- 160 ms pour l'apparition, 220 ms pour les feuilles. Courbe ease-out.
- Transformations et opacité seulement. Pas de rebond, pas de parallaxe.
- `prefers-reduced-motion` : toutes les animations sont coupées.
- Appui long : vibration légère, aucune animation de gonflement.

### Ton éditorial

- Phrases courtes, tutoiement, vocabulaire concret de la mode (haut, veste, pantalon).
- Boutons à l'impératif et précis : « Porter cette tenue », « Composer », « Ajouter une pièce ».
- Erreurs : ce qui s'est passé, puis quoi faire. « Cette photo ne s'ouvre pas. Essaie un autre fichier. »
- Jamais « Oups », jamais « Super ! », jamais de point d'exclamation.
- Pas d'emoji dans l'interface.

## 3. Moments clés

### Aujourd'hui (accueil)

- En-tête : jour et date en Newsreader (« Samedi 27 décembre »), météo sur une ligne.
- Tenue du jour : grande photo du haut ou de la veste (ratio 4:5), puis les pièces avec leur nom et « porté N fois ».
- Actions : **Porter cette tenue** (principale) et **Autre proposition** (secondaire).
- Pas de statistiques en haut de l'écran.

### Penderie vide

- Titre : « Ta penderie commence ici. »
- Texte : « Ajoute une pièce à la fois. Une photo suffit. »
- Un seul bouton : **Ajouter une pièce**. Pas d'illustration.

### Chargement et erreur

- Chargement : rectangles gris au ratio 3:4, sans balayage lumineux.
- Erreur : bandeau sous l'en-tête, texte court, bouton **Réessayer**. Jamais d'écran plein rouge.

### Notifications et widget

- Notification à 7 h 30, si activée : « Ta tenue du jour est prête. » Une seule ligne.
- Widget 2×2 : photo de la tenue du jour, nom de la pièce principale dessous. Un tap ouvre Aujourd'hui.

## 4. Structure

Onglets : **Aujourd'hui · Penderie · Planifier · Journal**.
- Planifier : calendrier mensuel avec la tenue prévue pour chaque jour.

## 5. Interdit

- Dégradés, verre dépoli, icônes colorées, emoji dans l'interface.
- Texte centré sur plus de deux lignes.
- Fond crème et accent cognac par défaut.
- Statistiques décoratives.

## 6. Données nécessaires

- Chaque pièce doit avoir un compteur `porte` (nombre entier, 0 par défaut), incrémenté à « Porter cette tenue ».
- Chaque pièce a une `zone` et un `style`, comme aujourd'hui.
