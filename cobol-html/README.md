# Défi IBM Z Xplore Advanced : COBOL et HTML

Programme COBOL exécuté sur **z/OS 3.1** (système IBM Z Xplore). Il lit des données produits au format **JSON** et génère un **prospectus de supermarché en HTML**.

> Le code de départ est fourni par IBM dans le cadre du parcours [IBM Z Xplore](https://www.ibm.com/z/resources/zxplore). Il contenait volontairement des erreurs. Ce dépôt présente **mon diagnostic et mes corrections**.

---

## Ce que fait le programme

1. Le **JCL** (`jcl/JSONJCL.jcl`) compile le programme COBOL, puis l'exécute en lui fournissant un document JSON (liste de produits : nom, prix, date de péremption, image).
2. Le programme COBOL (`cobol/CBLJSON.cbl`) transforme ce JSON en structure de données COBOL avec l'instruction **`JSON PARSE`**.
3. Il applique une remise de **50 %** aux produits proches de leur date de péremption.
4. Il écrit le prospectus dans un fichier de sortie, en texte brut ou en **HTML** selon le paramètre reçu.

Résultat final : [`output/flyer.html`](output/flyer.html)

---

## Problèmes identifiés et corrigés

| # | Problème | Cause | Correction |
|---|----------|-------|------------|
| 1 | **2 erreurs de syntaxe COBOL** | Erreurs signalées par IBM Z Open Editor | Corrigées jusqu'à obtenir 0 erreur à la compilation |
| 2 | **ABEND U4038** à l'exécution | Le nom de fichier déclaré dans le COBOL (`SELECT ... ASSIGN TO`) ne correspondait pas au nom DD défini dans le JCL | Alignement du nom DD entre le programme et le JCL |
| 3 | **Titre « Corner Grocery Store » absent** | La ligne dépassait la **colonne 72**. En COBOL format fixe, les colonnes 73 à 80 sont ignorées par le compilateur | Ligne remise en forme dans la zone B (colonnes 12 à 72) |
| 4 | **Prospectus en texte brut** | Le programme attend un paramètre pour activer le format HTML | Ajout du paramètre `PARM` sur l'instruction `EXEC` du JCL. Le programme le reçoit via la `LINKAGE SECTION` |
| 5 | **Symbole `$` absent des prix** | Le symbole monétaire n'était pas produit lors du formatage du prix | Correction du formatage du prix dans le code |
| 6 | **Images des produits absentes** | La structure COBOL utilisée par `JSON PARSE` ne contenait pas de champ pour la clé image du JSON : la clé était ignorée sans erreur | Ajout du champ dans la structure de données et utilisation dans la balise `<img>` |

Résultat : job terminé avec un code retour **CC 0000** et défi validé par le job de contrôle IBM.

---

## Ce que j'ai appris

- **Format fixe COBOL** : colonne 7 (indicateur, `*` = commentaire), zone A (8-11), zone B (12-72), colonnes 73-80 ignorées.
- **Lien COBOL ↔ JCL** : un programme ne connaît que des **noms DD**. C'est le JCL qui les associe aux vrais fichiers (data sets).
- **Lecture d'un ABEND** : analyser la sortie du job (spool) pour remonter à la cause réelle.
- **Passage de paramètres** : `PARM` dans le JCL, puis `LINKAGE SECTION` et `PROCEDURE DIVISION USING` côté COBOL.
- **COBOL moderne** : `JSON PARSE` associe les clés JSON aux champs COBOL **par leur nom**.

---

## Environnement

- IBM Z Xplore (z/OS 3.1, z/OSMF)
- VS Code + IBM Z Open Editor + Zowe Explorer
- Zowe CLI

## Structure du dépôt

```
cobol/CBLJSON.cbl    Programme COBOL corrigé
jcl/JSONJCL.jcl      JCL de compilation et d'exécution
output/flyer.html    Prospectus HTML généré
```