# Kanji Learning System

Système d'apprentissage progressif des kanji japonais avec QCM adaptatif.

## Caractéristiques

- **250 kanji** avec exemples contextuels
- **Système progressif** — apprentissage par palliers de 10 mots
- **QCM varié** — mélange de questions Kanji→Traduction, Hiragana→Kanji, Traduction→Kanji
- **Sauvegarde locale** — tes progrès sont mémorisés automatiquement
- **Responsive** — fonctionne sur mobile et desktop

## Accès en ligne

https://[ton-username].github.io/kanji-learning

## Installation locale

### Option 1 : Via GitHub Pages (recommandé)

1. **Crée un compte GitHub** si tu n'en as pas : https://github.com/join

2. **Crée un nouveau repository** :
   - Va sur https://github.com/new
   - Nomme-le `kanji-learning`
   - Clique "Create repository"

3. **Upload les fichiers** :
   - Clique "Add file" → "Upload files"
   - Glisse-dépose `index.html` dans le navigateur
   - Commit les changements

4. **Active GitHub Pages** :
   - Va dans "Settings" de ton repo
   - Descends jusqu'à "Pages"
   - Change "Branch" de "None" à "main"
   - Clique "Save"

5. **Accède à ton app** :
   - Attends 30 secondes
   - Va sur `https://[ton-username].github.io/kanji-learning`
   - C'est prêt !

### Option 2 : Ouvrir en local

Simplement ouvre `index.html` dans ton navigateur. Ça marche hors ligne.

## Comment utiliser

1. **Apprends des mots** — clique "Apprendre" sur un mot à droite
2. **Vois les exemples** — une modal s'ouvre avec 2-3 usages du kanji
3. **Chaque 10 mots** — un QCM se déclenche automatiquement
4. **Les QCM varient** — parfois tu vois le kanji, parfois le hiragana, parfois la traduction
5. **Tes données** sont sauvegardées automatiquement

## Structure des données

Chaque kanji contient :
- Le kanji
- Romanji (prononciation)
- Kana (écriture hiragana)
- Traduction
- 2-3 exemples avec contexte

## Technologie

- HTML5 / CSS3 / JavaScript vanilla
- Pas de dépendances externes
- Stockage local du navigateur (localStorage)

## Personnalisation

Ouvrir `index.html` dans un éditeur de texte pour modifier :
- Les couleurs (cherche `#0F2138`, `#1F9E92`, `#D9A526`)
- Les kanji et exemples (cherche `KANJI_WORDS = [`)
- Les seuils de QCM (par défaut tous les 10 mots)

---

**Besoin d'aide ?** Contacte Garlann NIZON ou consulte la documentation GitHub.
