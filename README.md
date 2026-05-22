# Cubons V17.2 — industrielle propre

Application terrain de cubage forestier, structurée pour rester fiable avant l’ajout futur de tarifs feuillus complémentaires.

## Version actuelle

**V17.2 industrielle propre**

Base de départ : **V17.1 Schaeffer résineux — export séparé**.

Objectif de cette version : consolider l’existant sans changer la logique métier validée.

---

## Corrections intégrées

### 1. Synchronisation session / nom du fichier

Le nom saisi lors de la création d’une session est automatiquement repris dans le champ :

`Paramétrages du chantier > Nom du fichier`

Le nom de session et le nom du fichier restent synchronisés.

### 2. Feuilles Excel prévues scindées

Le bloc **Feuilles Excel prévues** distingue désormais clairement :

- export feuillus ;
- export résineux.

### 3. Groupes métier complets

Les regroupements sont désormais fondés sur :

`Parcelle forestière + Essence + Qualité`

Cette logique est appliquée dans :

- Synthèse par essence ;
- Feuilles Excel prévues ;
- Export feuillus ;
- Export résineux.

---

## Logique métier conservée

### Feuillus

- cubage Adrian II ;
- chêne supérieur : Adrian I partiel ;
- export vers `modele-cubage-feuillus.xlsx`.

### Résineux

- Schaeffer rapide ;
- saisie de la hauteur moyenne de découpe des arbres de diamètre 45 cm ;
- calcul :

```text
V45 = 0,4 × 0,45² × H
```

- cubage unitaire :

```text
V = (V45 / 1400) × (D - 5) × (D - 10)
```

avec :

- `D` en centimètres ;
- `V` en mètres cubes.

Export vers `modele-cubage-resineux.xlsx`.

---

## Architecture logique

La version conserve une logique en couches :

```text
UI → STATE → ENGINE → EXPORT
```

### UI

Gestion des onglets, boutons, formulaires et affichages terrain.

### STATE

Gestion de la session active, des arbres, des parcelles, des qualités, du verrouillage et des paramètres résineux.

### ENGINE

Calculs de cubage :

- feuillus ;
- chêne supérieur ;
- résineux Schaeffer V45.

### EXPORT

Routage séparé :

- feuillus ;
- résineux.

Vérification des grilles et des modèles avant écriture.

---

## Robustesse

Cette version renforce :

- la cohérence session / nom de fichier ;
- la séparation feuillus / résineux ;
- les groupes parcelle + essence + qualité ;
- les contrôles avant export ;
- le versioning interne.

---

## Versioning

Chaque session contient :

- `appVersion = 17.2-industrielle-propre` ;
- `schemaVersion = 4`.

La V17.1 reste la base de retour arrière fonctionnelle.

---

## Tests internes

Dans la console navigateur :

```javascript
window.CUBONS_SELF_TESTS()
```

Les tests vérifient notamment :

- le moteur feuillus ;
- le moteur Schaeffer ;
- le chêne supérieur ;
- les adresses Excel ;
- les groupes parcelle + essence + qualité ;
- la version de session.

---

## Fichiers nécessaires

```text
index.html
app.js
styles.css
manifest.webmanifest
service-worker.js
jszip.min.js
modele-cubage-feuillus.xlsx
modele-cubage-resineux.xlsx
icon-192.png
icon-512.png
README.md
```

---

## Roadmap

Prochaine étape conseillée :

**V18 — Tarifs feuillus complémentaires**

À n’engager qu’après validation terrain complète de la V17.2.
