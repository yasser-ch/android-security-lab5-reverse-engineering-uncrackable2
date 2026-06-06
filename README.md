# 🔓 Lab 5 : Reverse Engineering de UnCrackable Level 2

## Repo Name : `android-security-lab5-reverse-engineering-uncrackable2`

---

## Objectif

Analyser une application Android qui cache sa logique de vérification dans une **bibliothèque native** (`.so`). L'objectif est de retrouver le secret caché en suivant le chemin de la donnée depuis l'interface Java jusqu'au code natif C++.

---

## Objectifs Pédagogiques

- Comprendre le rôle d'un APK et sa structure interne
- Identifier le point de départ d'une vérification dans `MainActivity`
- Reconnaître `System.loadLibrary` et les méthodes `native` en Java
- Localiser un fichier `.so` dans un APK
- Ouvrir une bibliothèque native dans **Ghidra**
- Retrouver une fonction JNI exportée
- Repérer une comparaison de chaînes avec `strncmp`
- Décoder une valeur hexadécimale ASCII
- Retrouver et valider le secret final

---

## Prérequis

- Connaissances de base Android (Activity, Java)
- Terminal + commandes de base
- `adb` installé et fonctionnel
- Émulateur Android ou appareil de test

---

## Outils Nécessaires

| Outil | Usage |
|-------|-------|
| `adb` | Installer l'APK sur l'émulateur |
| JADX GUI | Décompiler le code Java de l'APK |
| Ghidra | Analyser la bibliothèque native `.so` |
| `unzip` | Extraire le contenu de l'APK |
| Python | Décoder la valeur hexadécimale |

**APK cible :** OWASP UnCrackable Level 2
```
https://mas.owasp.org/crackmes/Android/
```

---

## Flux Logique de l'Application

```
Utilisateur (saisie texte)
      ↓
MainActivity
      ↓
CodeCheck.a(userInput)
      ↓
CodeCheck.bar(userInput)  ← méthode native
      ↓
libfoo.so (bibliothèque C++)
      ↓
strncmp(input, secret)
      ↓
succès / échec
```

---

## Partie 1 — Découverte de l'Application

### Étape 1 — Installer et lancer l'APK

```bash
adb install UnCrackable-Level2.apk
```

**À observer :**
- Interface simple avec champ de saisie et bouton de validation
- L'application attend une chaîne précise

### Étape 2 — Tester des valeurs incorrectes

Saisir des valeurs de test : `test`, `1234`, `hello`, `android`

**À observer :**
- Une mauvaise valeur provoque un message d'erreur
- L'application contient donc une logique de comparaison avec un secret

**Checkpoint :** Il est clair que l'application attend une chaîne précise ✓

---

## Partie 2 — Trouver le Point de Vérification

### Étape 3 — Décompiler l'APK avec JADX

```bash
jadx-gui UnCrackable-Level2.apk
```

Chercher la classe `MainActivity` dans l'arborescence.

**À observer :**
- `MainActivity` est le point d'entrée de la logique
- L'entrée utilisateur est récupérée et transmise à une autre classe

### Étape 4 — Repérer l'appel de validation

```java
// Exemple conceptuel dans MainActivity
String userInput = editText.getText().toString();
if (m.a(userInput)) {
    // succès
} else {
    // erreur
}
```

**À observer :**
- La vérification est déléguée à un objet externe `m.a(...)`
- `MainActivity` ne contient pas le secret directement

**Checkpoint :** La vérification n'est pas faite directement dans `MainActivity` ✓

---

## Partie 3 — Comprendre la Classe CodeCheck

### Étape 5 — Identifier la classe de vérification

Chercher la classe `CodeCheck` dans JADX.

```java
// Structure de CodeCheck
public class CodeCheck {
    static {
        System.loadLibrary("foo");  // charge libfoo.so
    }

    private native boolean bar(String s);  // implémentée en C++

    public boolean a(String s) {
        return bar(s);
    }
}
```

**Éléments clés :**

| Élément | Signification |
|---------|--------------|
| `System.loadLibrary("foo")` | Charge la bibliothèque native `libfoo.so` |
| `native boolean bar(String s)` | Méthode implémentée en C++, pas en Java |

**Pourquoi c'est important :**
Le secret n'est pas dans le code Java — il faut aller lire la bibliothèque native.

**Checkpoint :** La vérification se fait dans une bibliothèque native ✓

---

## Partie 4 — Retrouver la Bibliothèque Native

### Étape 6 — Extraire le contenu de l'APK

```bash
unzip UnCrackable-Level2.apk -d uncrackable_l2
ls -R uncrackable_l2/lib
```

**Structure attendue :**
```
uncrackable_l2/lib/
├── arm64-v8a/
│   └── libfoo.so
├── armeabi-v7a/
│   └── libfoo.so
└── x86/
    └── libfoo.so
```

> Une seule architecture suffit pour l'analyse statique (ex. `x86` pour l'émulateur)

**Checkpoint :** `libfoo.so` localisée dans l'APK ✓

---

## Partie 5 — Analyser le Code Natif avec Ghidra

### Étape 7 — Importer libfoo.so dans Ghidra

```
1. Lancer Ghidra
2. Créer un nouveau projet
3. Importer : uncrackable_l2/lib/x86/libfoo.so
4. Lancer l'analyse automatique
```

**À observer :**
- Ghidra charge les fonctions, symboles et chaînes
- Le décompilateur produit un pseudo-code lisible

### Étape 8 — Chercher la fonction JNI liée à `bar`

Les fonctions JNI suivent ce schéma de nommage :
```
Java_[package]_[Classe]_[méthode]
```

Chercher dans Ghidra :
```
Java_sg_vantagepoint_uncrackable2_CodeCheck_bar
```

**À observer :**
- La fonction JNI correspondant à `CodeCheck.bar` est identifiée
- C'est l'équivalent natif de la méthode Java `bar`

**Checkpoint :** Fonction native de vérification identifiée ✓

---

## Partie 6 — Comprendre la Comparaison avec strncmp

### Étape 9 — Lire le pseudo-code de la fonction native

Dans Ghidra, afficher le pseudo-code et chercher `strncmp`.

**À observer :**
- La fonction `bar` compare l'entrée utilisateur à une chaîne secrète
- `strncmp(input, secret, length)` effectue la comparaison

```c
// Pseudo-code simplifié dans Ghidra
int Java_..._CodeCheck_bar(JNIEnv *env, jobject this, jstring input) {
    const char *s = (*env)->GetStringUTFChars(env, input, 0);
    return strncmp(s, secret_string, 23) == 0;
}
```

### Étape 10 — Retrouver la valeur comparée

La valeur secrète est stockée en hexadécimal ASCII dans la bibliothèque :

```
6873696620656874206c6c6120726f6620736b6e616854
```

**Checkpoint :** Chaîne encodée identifiée dans Ghidra ✓

---

## Partie 7 — Décoder le Secret

### Étape 11 — Convertir l'hexadécimal en ASCII

```python
hex_data = "6873696620656874206c6c6120726f6620736b6e616854"
print(bytes.fromhex(hex_data).decode("ascii"))
# Résultat : hsif eht lla rof sknahT
```

### Étape 12 — Inverser la chaîne

```python
s = "hsif eht lla rof sknahT"
print(s[::-1])
# Résultat : Thanks for all the fish
```

**Le secret est :**
```
Thanks for all the fish
```

**Checkpoint :** Secret final obtenu ✓

---

## Partie 8 — Valider la Solution

### Étape 13 — Tester dans l'application

Saisir dans le champ texte de l'application :
```
Thanks for all the fish
```

**Résultat attendu :** L'application accepte la valeur et affiche un message de succès.

---

## Résumé des Techniques Utilisées

| Étape | Outil | Technique |
|-------|-------|-----------|
| Analyse comportementale | Émulateur | Test manuel |
| Décompilation Java | JADX GUI | Lecture de `CodeCheck` |
| Extraction `.so` | unzip | Contenu APK |
| Analyse native | Ghidra | Désassemblage + décompilation |
| Décodage | Python | Hex → ASCII → inversion |

---

## Leçon Clé

> Une logique sensible peut être déplacée du code Java vers le code natif pour rendre l'analyse plus difficile. Cela ne la rend pas impossible — il faut simplement aller plus loin avec des outils comme Ghidra.

**Méthode à retenir :**
1. Observer le comportement
2. Suivre la donnée utilisateur
3. Identifier la classe Java de traitement
4. Repérer l'appel à une bibliothèque native
5. Ouvrir la bibliothèque dans Ghidra
6. Chercher `strncmp` ou comparaison similaire
7. Extraire et décoder la valeur cachée

---

## Référence du Lab

- **Numéro du lab :** 5 (Sécurité Android)
- **Titre :** Reverse Engineering de UnCrackable Level 2
- **APK cible :** OWASP UnCrackable Android Level 2
- **Outils :** JADX GUI, Ghidra, Python, adb
- **Concepts clés :** JNI, bibliothèque native, strncmp, décompilation, décodage hexadécimal
