# SBOM CycloneDX Viewer

Visualisateur interactif de SBOM (Software Bill of Materials) au format **CycloneDX XML**, entièrement côté client. Aucune donnée n'est transmise à un serveur — tout le traitement s'effectue dans le navigateur.

![Format](https://img.shields.io/badge/format-CycloneDX%20XML-blue)
![Licence](https://img.shields.io/badge/licence-MIT-green)
![Dépendances](https://img.shields.io/badge/dépendances-0-brightgreen)
![Navigateur](https://img.shields.io/badge/navigateur-Chrome%20%7C%20Firefox%20%7C%20Edge%20%7C%20Safari-orange)

---

## Fonctionnalités

### Arbre de dépendances récursif

- Arbre complet et illimité en profondeur avec **lazy loading** (chargement à la demande des sous-arbres)
- Un même composant peut apparaître dans **plusieurs branches** (pas de déduplication globale)
- **Détection de cycles** avec badge visuel `⟳ cycle`
- Boutons **Tout déplier / Tout replier** et curseur de profondeur pour déplier jusqu'à un niveau donné
- Compteur de dépendances directes sur chaque nœud

### Recherche avec chemin parent

- La recherche dans l'onglet Dépendances affiche le **chemin complet depuis la racine** pour chaque résultat
- Tous les chemins possibles sont calculés via un parcours ascendant du graphe de dépendances inversé (reverse dependency map)
- Le composant trouvé est surligné avec le badge `★ TROUVÉ`
- Jusqu'à 10 chemins affichés par composant, avec protection contre les cycles

### Panneau de détail

- Clic sur n'importe quel composant pour ouvrir un panneau latéral avec :
  - Nom complet, version, type, PURL
  - Licences associées
  - Hashes (SHA-256, MD5, etc.)
---

## Démarrage rapide

### Option 1 — Ouverture directe

Ouvrir `sbom-viewer.html` dans un navigateur. C'est tout.

### Option 2 — Serveur local

```bash
# Python
python3 -m http.server 8000

# Node.js
npx serve .
```

Puis ouvrir `http://localhost:8000/sbom-viewer.html`.

### Utilisation

1. Glisser-déposer un fichier CycloneDX XML sur la zone d'upload, ou cliquer pour sélectionner un fichier
2. Naviguer entre les onglets **Dépendances**, **Vulnérabilités** et **Licences**
3. Utiliser la barre de recherche pour filtrer les résultats (recherche par nom, groupe, PURL, CVE ou licence)
4. Cliquer sur un composant pour ouvrir le panneau de détail

---

## Format supporté

| Format | Support |
|--------|---------|
| CycloneDX XML (1.0 → 1.6) | ✅ |
| CycloneDX JSON | ❌ (conversion possible via [CycloneDX Web Tool](https://cyclonedx.github.io/cyclonedx-web-tool)) |
| SPDX | ❌ |

Le parser extrait les éléments suivants du XML CycloneDX :

- **Metadata** : nom du composant principal, version, spec version, timestamp, outils de génération, numéro de série
- **Components** : nom, version, groupe, type, bom-ref, PURL, description, licences, hashes
- **Dependencies** : relations `dependency > dependency` (bom-ref)
- **Vulnerabilities** : id, source, sévérité, score CVSS, description, recommandation, composants affectés

---

## Architecture

```
sbom-viewer.html          ← Fichier unique, zéro dépendance externe
│
├── Parser CycloneDX XML  ← DOMParser natif du navigateur
│   ├── Extraction metadata
│   ├── Extraction components
│   ├── Extraction dependencies
│   └── Extraction vulnerabilities
│
├── Moteur d'arbre
│   ├── depMap (parent → [enfants])
│   ├── reverseDepMap (enfant → [parents])    ← pour la recherche ascendante
│   ├── Lazy loading des sous-arbres
│   └── Détection de cycles par branche
│
├── Recherche
│   ├── Mode normal : filtrage des composants racines
│   └── Mode recherche : findAllPathsToRoot() → chemins complets
│
└── Vues
    ├── Arbre de dépendances
    ├── Tableau vulnérabilités
    └── Tableau licences
```

### Choix techniques

- **Zéro dépendance** : pas de framework JS, pas de build step — un seul fichier HTML autonome
- **Lazy loading** : les sous-arbres ne sont rendus qu'à l'ouverture du nœud parent, permettant de gérer des SBOM avec des milliers de composants
- **Cycle detection per-branch** : contrairement à une déduplication globale (qui masque les sous-arbres partagés), la détection se fait par branche via un `ancestorPath`. Un même composant peut donc apparaître sous plusieurs parents
- **Reverse dependency map** : construite à partir des relations `dependency`, elle permet de remonter instantanément de n'importe quel composant vers toutes les racines

---

## Comparaison avec les outils existants

| Fonctionnalité | SBOM Viewer | [Sunshine](https://cyclonedx.github.io/Sunshine/) | [Dependency-Track](https://dependencytrack.org/) | [sbomviewer.com](https://sbomviewer.com) |
|---|---|---|---|---|
| CycloneDX XML natif | ✅ | ❌ (JSON) | ✅ | ✅ |
| Arbre récursif complet | ✅ | Sunburst | Tableaux | Basique |
| Recherche + parents | ✅ | SQL query | ❌ | ❌ |
| 100% client-side | ✅ | ✅ | ❌ (serveur) | ✅ |
| Enrichissement CVE | ❌ | ✅ (EPSS/KEV) | ✅ (multi-sources) | ❌ |
| Zéro dépendance | ✅ | ❌ (Python CLI) | ❌ (Java) | ❌ (.NET) |

---

## Génération d'un SBOM CycloneDX

Pour générer un SBOM CycloneDX XML à partir de vos projets :

```bash
# Maven (Java)
mvn org.cyclonedx:cyclonedx-maven-plugin:makeAggregateBom -DoutputFormat=xml

# Gradle (Java)
gradle cyclonedxBom

# npm (Node.js)
npx @cyclonedx/cyclonedx-npm --output-format xml --output-file sbom.xml

# pip (Python)
cyclonedx-py environment -o sbom.xml --output-format xml

# Syft (universel — images, repos)
syft <source> -o cyclonedx-xml=sbom.xml

# Trivy (universel)
trivy fs --format cyclonedx --output sbom.xml .
```

---

## Limitations connues

- **CycloneDX XML uniquement** — les formats JSON, SPDX et SWID ne sont pas supportés (conversion préalable nécessaire)
- **Pas d'enrichissement de vulnérabilités** — l'outil affiche les vulnérabilités présentes dans le SBOM mais ne consulte pas de base externe (NVD, OSV, EPSS)
- **Pas de persistance** — les données ne sont pas sauvegardées entre les sessions
- **SBOM très volumineux (>10 000 composants)** — le "Tout déplier" peut être lent ; préférer le curseur de profondeur

---

