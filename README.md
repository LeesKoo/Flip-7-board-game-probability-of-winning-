# Flip 7 – Règles du jeu

## Objectif

Piocher des cartes pour accumuler un maximum de points **sans tomber sur un doublon**.
Le premier à dépasser **200 points** en fin de manche gagne la partie.

## Matériel

- **94 cartes** :
  - **79 Numéros** (0 à 12) : un seul 0, un seul 1, deux 2, trois 3… douze 12.
  - **6 Bonus** : +2, +4, +6, +8, +10, ×2
  - **9 Spéciales** : 3× Stop, 3× Trois à la suite, 3× Seconde Chance

## Déroulement d'une manche

### 1. Distribution initiale

Le Donneur distribue une carte face visible à chaque joueur (lui-même inclus).
Si une Spéciale apparaît, on la résout immédiatement.

### 2. Tour de table

Le Donneur interroge chaque joueur actif, en commençant par son voisin de gauche.
Chaque joueur choisit :

| Choix | Effet |
|-------|-------|
| **Encore** | Reçoit la carte du dessus, face visible |
| **Stop** | Quitte la manche et **garde ses points** |

### 3. Le risque

Si la carte reçue est un **Numéro déjà devant vous** → vous « sautez » :
- Manche terminée
- **0 point** (bonus compris)
- Cartes retournées face cachée

### 4. Fin de manche

La manche s'arrête quand :
- Plus aucun joueur n'est actif, **ou**
- Un joueur aligne **7 Numéros différents** (le 0 compte, Bonus/Spéciales non) → **Flip 7**

## Cartes Spéciales

| Carte | Effet |
|-------|-------|
| **Stop** | Vous désignez un joueur actif (vous y compris) ; il quitte la manche mais **garde ses points** |
| **Trois à la suite** | Le joueur ciblé **doit** piocher 3 cartes une par une. S'il saute ou fait un Flip 7, il s'arrête immédiatement |
| **Seconde Chance** | Se garde devant soi. Si on pioche un doublon, on défausse la Seconde Chance **et** le doublon → on reste en jeu. Une seule à la fois ; une seconde se transmet à un autre joueur actif |

## Calcul du score (ordre strict)

1. Additionner les cartes **Numéro**
2. Si **×2** présent → doubler ce total
3. Ajouter les **Bonus fixes** (+2, +4, +6, +8, +10)
4. Ajouter **+15** si **Flip 7** réalisé

> ⚠️ Le ×2 ne double **ni** les Bonus fixes **ni** les 15 points du Flip 7.
> Un ×2 sans aucun Numéro ne vaut 0.

### Exemple

Arrêt avec `3, 5, 7, 10, 11, ×2, +4` :

```
(3 + 5 + 7 + 10 + 11) = 36
36 × 2                   = 72
72 + 4                   = 76 points
```

## Fin de partie

- Le seuil de 200 se vérifie **en fin de manche**, tous les scores comptés.
- Le joueur au **plus haut total** l'emporte.
- **Égalité en tête** : manches supplémentaires jusqu'à désigner un unique gagnant.   
