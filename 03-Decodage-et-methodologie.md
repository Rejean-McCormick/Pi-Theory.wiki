# Décodage et méthodologie

## Statut historique du décodage

La découverte initiale des blocs a été **exploratoire**. Les règles n'ont pas été fixées avant l'observation des résultats.

La chronologie correcte est :

```text
exploration
→ structure trouvée
→ règles stabilisées
→ reproductibilité ex post
→ futurs tests prospectifs
```

Il ne faut donc pas présenter le résultat initial comme une expérience préenregistrée ou lui attribuer une probabilité a priori calculée après coup.

## Fenêtre canonique

La fenêtre de travail v13 est issue des premières décimales de π et conduit, sous le pipeline final stabilisé, à six blocs :

```text
M
BIEN
GIHECEF
JNON
B0UM
SIZE
```

Le fait reproductible est que **les règles finales permettent de reproduire ces sorties**. La signification des sorties reste une interprétation.

## Couches à distinguer

### 1. Donnée

La suite numérique de π est objective et fixe.

### 2. Transformation

Le pipeline applique des opérations déterminées : inversion de fenêtre, segmentation, conversions numériques/alphabet, opérations propres à certains blocs et lectures phonétiques.

### 3. Sortie

Les tokens obtenus peuvent être reproduits sous les règles finales.

### 4. Interprétation

`M → cohésion`, `BIEN → orientation`, `B0UM → seuil`, etc., sont des lectures structurales et non des théorèmes sur π.

## Degrés de liberté

Le programme de recherche doit quantifier notamment :

- choix de fenêtre ;
- choix de direction ;
- segmentation ;
- base 10 ;
- correspondance nombre-lettre ;
- `0 → O` ;
- addition ou regroupement de sous-blocs ;
- choix de langue ;
- proximité phonétique ;
- sélection sémantique.

Ces libertés sont essentielles pour construire des null models honnêtes.

## Ce qui a été retiré du noyau

Ne sont plus défendus comme preuves :

- l'affirmation que les règles étaient fixées a priori ;
- des probabilités « astronomiques » improvisées ;
- `GIHECEF = Joseph` et `JNON = Junon` comme définitions nécessaires ;
- des mots-cibles trouvés après de nombreux essais ;
- la lecture miroir comme seconde cosmogonie indépendante.

## Direction future

Le décodage ne gagnera en force que si des règles sont gelées **avant** d'examiner de nouvelles données, puis comparées à π, d'autres constantes et des séquences aléatoires sous exactement la même liberté d'analyse.
