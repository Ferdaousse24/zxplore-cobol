# Mon parcours IBM Z Xplore

Exercices pratiques réalisés sur un **vrai système z/OS 3.1** mis à disposition par IBM dans le cadre du programme [IBM Z Xplore](https://www.ibm.com/z/resources/zxplore).

Je me forme au développement mainframe (COBOL, JCL, z/OS) dans le cadre d'une reconversion vers un poste d'analyste-développeuse. Ce dépôt documente ce que j'ai pratiqué, les erreurs rencontrées et la façon dont je les ai résolues.

> Le code de départ des défis est fourni par IBM. Mon travail porte sur les corrections, les modifications, l'exécution et l'analyse.

---

## Défis réalisés

| Défi | Niveau | Compétences | Dossier |
|------|--------|-------------|---------|
| COBOL et HTML | Advanced | COBOL, `JSON PARSE`, format fixe (colonnes), passage de `PARM`, débogage d'ABEND U4038 | [cobol-html](cobol-html/) |
| PDS1 / PDS2 | Advanced | Data sets partitionnés, membres, concaténation, tri DFSORT, allocation d'espace | [datasets](datasets/) |
| USS2 | Advanced | z/OS UNIX (USS), shell, droits `chmod`, correction de script | [uss-shell](uss-shell/) |
| Zowe CLI et VSAM | Advanced | Zowe CLI, attributs de data sets (LRECL, BLKSIZE), VSAM KSDS, IDCAMS (`REPRO`, `PRINT`) | [zowe-vsam](zowe-vsam/) |

**Badge obtenu** : IBM Z Xplore – Concepts (mai 2026)
**En cours** : parcours Advanced

---

## Ce que j'ai appris en résumé

### COBOL
- Structure en 4 divisions : `IDENTIFICATION`, `ENVIRONMENT`, `DATA`, `PROCEDURE`.
- Format fixe : colonne 7 (indicateur, `*` = commentaire), zone A (8-11), zone B (12-72). Les colonnes 73 à 80 sont ignorées.
- Un programme ne connaît que des **noms DD** : c'est le JCL qui les associe aux vrais fichiers.
- `JSON PARSE` associe les clés JSON aux champs COBOL par leur nom.

### JCL
- Structure d'un job : `JOB` → `EXEC` (une étape) → `DD` (les fichiers de l'étape).
- Concaténation de fichiers en entrée, données instream (`DD *`), symboles (`&SYSUID`), paramètres (`PARM`).
- Utilitaires : **DFSORT** (`SORT FIELDS=...`) et **IDCAMS** (`REPRO`, `PRINT`).

### Data sets et VSAM
- PS (séquentiel), PDS (partitionné, avec des membres), VSAM (KSDS, ESDS, RRDS).
- Attributs RECFM, LRECL et BLKSIZE. Allocation en pistes (TRK) ou en cylindres (CYL).
- Un KSDS est un cluster de 3 éléments (cluster, DATA, INDEX) et se charge dans l'ordre croissant des clés.
- 
### Assembleur
- Chaîne de construction : source (`.s`) → `as` (assemblage) → objet (`.o`) → `ld` (édition de liens) → exécutable.
- Structure d'un programme : liaison standard (entrée et retour à l'appelant), logique principale, sous-programmes et zones de travail.
- Instructions de base : `MVI`, `MVC` (déplacement de données), `BCT` (boucle avec compteur), `BAS` (appel de sous-programme).
- Pas d'instruction d'affichage : le programme passe par un service système (`BPX1WRT`).
- 
### Diagnostic
- Lire la sortie d'un job (spool : JESMSGLG, SYSPRINT, SYSOUT) pour comprendre une erreur.
- Codes retour (CC 0000, 0004, 0008, 0012…), ABEND et messages IDCAMS (`IDC…`).

---

## Environnement

- **Système** : z/OS 3.1 (IBM Z Xplore), z/OSMF
- **Outils** : VS Code, IBM Z Open Editor, Zowe Explorer, Zowe CLI
- **Langages** : COBOL, JCL, shell z/OS UNIX

## Structure du dépôt

```
├── cobol-html/   Défi COBOL et HTML
├── datasets/     Défis PDS1 et PDS2
├── uss-shell/    Défi USS2
└── zowe-vsam/    Défi Zowe CLI et VSAM
```
