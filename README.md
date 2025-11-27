### agaricus-lepiota.arff

But du dataset :
Classifier les champignons en comestibles ou toxiques.

Colonnes (attributs) :
- attr0 : type de champignon (e = comestible, p = poison).
- attr1–attr22 : caractéristiques du champignon (forme, couleur, odeur, texture, anneau, habitat, etc.).
- Toutes sont des valeurs catégorielles représentant des traits morphologiques ou biologiques.
- class implicite dans attr0 (p/comestible).

### car.arff

But du dataset :
Évaluer la classe de sécurité ou d’acceptabilité d’une voiture (unacceptable, acceptable, good, very good) selon ses caractéristiques.

Colonnes :
- attr0 : niveau de prix (high, low, med, vhigh).
- attr1 : niveau de maintenance (high, low, med, vhigh).
- attr2 : nombre de portes (2,3,4,5more).
- attr3 : capacité du coffre (2,4,more).
- attr4 : taille de l’habitacle (big, med, small).
- attr5 : niveau de confort ou sécurité (high, low, med).
- class : acceptabilité de la voiture (unacc, acc, good, vgood).

### soybean-large.arff

But du dataset :
Identifier la maladie des plants de soja à partir de caractéristiques agricoles ou biologiques des plants.

Colonnes :
- class : type de maladie (diaporthe-stem-canker, charcoal-rot, rhizoctonia-root-rot, etc.).
- attr1–attr35 : traits numériques ou catégoriels liés aux plants ou à l’environnement (0,1,2,… ou ?) représentant symptômes, conditions de culture, anomalies, etc.
- ? : valeur manquante pour certaines observations.
- Toutes les colonnes sauf la première servent à prédire la maladie.