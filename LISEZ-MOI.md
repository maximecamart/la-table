# La table de la famille : mise en ligne

L'appli est un site web qu'on installe sur l'écran d'accueil du téléphone, comme une vraie application. Personne n'a besoin de compte : on crée une « table » avec un code à 8 caractères, puis chacun la rejoint avec ce code et choisit son prénom.

Il faut environ 15 minutes et c'est gratuit : Firebase sert de base de données et GitHub Pages héberge le site.

Pour voir l'appli avant de la configurer, ouvre `index.html` en double-cliquant dessus. Elle tourne alors en **mode démo** : tout reste sur ton appareil.

---

## 1. Créer le projet Firebase (base de données)

1. Va sur https://console.firebase.google.com et connecte-toi avec un compte Google.
2. Clique sur **Créer un projet** et appelle-le par exemple `la-table`. Tu peux désactiver Google Analytics, il ne sert à rien ici.
3. Dans le menu de gauche, ouvre **Créer → Firestore Database**, puis clique sur **Créer une base de données**.
   - Emplacement : `eur3 (europe-west)`.
   - Démarre en **mode production**.
4. Dans Firestore, ouvre l'onglet **Règles**. Remplace tout le contenu par celui du fichier `firestore.rules`, puis clique sur **Publier**.

## 2. Relier l'appli à Firebase

1. Dans Firebase, clique sur la roue dentée, puis **Paramètres du projet**.
2. En bas de la page, dans « Vos applications », clique sur l'icône **`</>`** (Web). Donne-lui un nom, par exemple `la-table-web`. Ne coche pas « Firebase Hosting ».
3. Firebase t'affiche un bloc `const firebaseConfig = { ... }`.
4. Ouvre `config.js` et remplace `window.FIREBASE_CONFIG = null;` par :
   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "…",
     authDomain: "…",
     projectId: "…",
     storageBucket: "…",
     messagingSenderId: "…",
     appId: "…"
   };
   ```
   Recopie les valeurs de ton bloc Firebase.

## 3. Mettre l'appli en ligne (GitHub Pages)

1. Crée un compte sur https://github.com si tu n'en as pas.
2. Clique sur **New repository**, appelle-le `la-table`, choisis **Public**, puis **Create repository**.
3. Clique sur **uploading an existing file** et glisse **tous les fichiers** du dossier : `index.html`, `config.js`, `manifest.json`, `sw.js` et les images `.png`. Clique ensuite sur **Commit changes**.
4. Va dans **Settings → Pages**. Sous « Branch », choisis `main` et `/ (root)`, puis clique sur **Save**.
5. Une ou deux minutes plus tard, l'appli est en ligne à l'adresse `https://TON-PSEUDO.github.io/la-table/`.

## 4. Lancer la famille

1. Ouvre l'adresse sur ton téléphone, touche **Créer la table de ma famille** et crée ton profil.
2. En bas de la page, touche **Envoyer l'invitation** et envoie-la sur le groupe WhatsApp de la famille.
3. Chacun ouvre le lien, choisit son prénom (ou crée son profil), puis installe l'appli :
   - **iPhone** : dans Safari, bouton Partager, puis « Sur l'écran d'accueil ».
   - **Android** : dans Chrome, menu ⋮, puis « Installer l'application ».

Si ta mère veut aussi répondre pour quelqu'un d'autre, elle peut toucher n'importe quelle case du planning.

---

## Bon à savoir

- **Confidentialité** : le code de la table sert de clé. Toute personne qui connaît le code peut voir et modifier la table, alors ne le publie pas. La clé `apiKey` qu'on voit dans `config.js` n'est pas un secret, c'est normal pour Firebase.
- **Coût** : le forfait gratuit de Firebase (« Spark ») couvre très largement une famille, avec 50 000 lectures par jour.
- **Modifier l'appli** : change le fichier sur GitHub. La nouvelle version arrive sur les téléphones à la prochaine ouverture de l'appli.
- **Changer de téléphone** : sur le nouveau téléphone, rouvre le lien d'invitation, puis choisis ton prénom dans la liste.
