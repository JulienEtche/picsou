# Nos Comptes — mise en route

Application web (PC + iPhone) qui remplace `Suivi_compte_2025.xlsx` : comptes de Julien, Justine et compte joint, budget par catégorie, épargne et bilan. Les données sont dans Firebase et se synchronisent en temps réel entre vos appareils. L'appli fonctionne aussi hors connexion : les saisies partent dès que le réseau revient.

Comptez environ 20 minutes, une seule fois.

## Contenu du dossier

| Fichier | Rôle | À mettre sur GitHub ? |
|---|---|---|
| `index.html` | l'application | oui |
| `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` | icône et installation sur iPhone | oui |
| `firestore.rules` | qui a le droit de lire et d'écrire | non (à coller dans Firebase) |
| `import-comptes-2025.json` | vos données 2025 tirées de l'Excel | **NON, jamais** : ce sont vos comptes |
| `LISEZMOI.md` | ce guide | au choix |

## 1. Créer le projet Firebase

1. Allez sur https://console.firebase.google.com et cliquez sur **Créer un projet**, par exemple `nos-comptes`. Google Analytics n'est pas utile.
2. Utilisez un projet distinct de celui de « Nos Menus », pour garder vos comptes à part.

## 2. Créer les comptes utilisateurs

1. Ouvrez **Authentication › Commencer** et activez **Adresse e-mail/Mot de passe**.
2. Dans l'onglet **Users**, cliquez sur **Ajouter un utilisateur**. Créez votre compte, puis celui de Justine.

L'appli n'a pas de bouton « Créer un compte » : seuls les utilisateurs que vous ajoutez ici peuvent se connecter. Le lien « Mot de passe oublié » fonctionne.

## 3. Relier l'appli à Firebase

1. Ouvrez **⚙ Paramètres du projet › Vos applications** et cliquez sur l'icône **Web `</>`**. Donnez un nom à l'appli. L'option Hosting n'est pas nécessaire.
2. Firebase affiche un bloc `const firebaseConfig = { apiKey: ..., ... }`.
3. Ouvrez `index.html` dans un éditeur de texte. Remplissez le bloc `FIREBASE_CONFIG` en haut du script avec ces valeurs, puis enregistrez.

La clé `apiKey` n'est pas un secret, elle peut être publique. Vos données sont protégées par la connexion et par les règles de l'étape 4.

## 4. Créer la base et la protéger

1. Ouvrez **Firestore Database › Créer une base de données**. Choisissez la région `europe-west1` (Belgique) ou `eur3`, puis démarrez en **mode production**.
2. Dans l'onglet **Règles**, collez le contenu de `firestore.rules`. **Remplacez les deux adresses d'exemple** par les vôtres, en minuscules, puis cliquez sur **Publier**.

Ajouter un utilisateur plus tard se fait en deux étapes : le créer dans Authentication, puis ajouter son e-mail dans les règles.

## 5. Mettre en ligne avec GitHub Pages

1. Sur GitHub, créez un dépôt, par exemple `nos-comptes`.
2. Envoyez-y `index.html`, `manifest.webmanifest` et les 4 images `.png`. **N'envoyez ni le fichier `.json` ni l'Excel.**
3. Ouvrez **Settings › Pages** et choisissez *Deploy from a branch*, branche `main`, dossier `/ (root)`.
4. Après une minute, l'appli est disponible à une adresse du type `https://<votre-compte>.github.io/nos-comptes/`.
5. Dans Firebase, ouvrez **Authentication › Settings › Domaines autorisés** et ajoutez `<votre-compte>.github.io`.

## 6. Importer vos données 2025

1. Sur le PC, ouvrez l'adresse et connectez-vous.
2. L'appli est vide : cliquez sur **Importer un fichier…** et choisissez `import-comptes-2025.json`.
3. Faites-le **une seule fois**, puis rangez ce fichier en lieu sûr.

L'import contient :

- les 3 comptes, avec leur solde de départ au 1er janvier 2025 ;
- 268 mouvements datés (janvier à juin 2025) ;
- 40 opérations récurrentes, tirées des lignes non datées de l'Excel (salaires, prêts, assurances…) ;
- 14 placements, avec leurs valeurs mois par mois (LDD, livrets, part sociale, Groupama, PERCO…) ;
- les 49 catégories de budget de l'Excel, rangées dans les mêmes groupes.

## 7. Installer sur iPhone

1. Ouvrez l'adresse dans **Safari** et connectez-vous.
2. Touchez **Partager › Sur l'écran d'accueil**. L'icône « Nos Comptes » s'ouvre alors en plein écran, comme une appli.
3. Justine fait la même chose avec son propre identifiant.

Sur PC, Chrome ou Edge proposent aussi **Installer l'application** dans la barre d'adresse.

---

## Utilisation au quotidien

- **Mouvements**
  - Le bouton **+** ajoute une opération. Si vous tapez un libellé déjà connu (« SFR », « Salaire »…), la catégorie, le type et le montant se remplissent tout seuls.
  - Le montant accepte la virgule et les additions, par exemple `5,35+2,93`.
- **Début de mois**
  - Le bandeau vert propose d'ajouter les opérations récurrentes en **prévu**.
  - Quand une opération passe sur le relevé, touchez ✓. Elle compte alors dans le solde réel.
  - Une opération prévue reste visible et entre seulement dans le solde **prévisionnel**, comme les colonnes « Etat » et « Prevision » de l'Excel.
- **Accueil**
  - Le bouton **Rapprocher** sert à saisir le solde affiché par la banque. L'écart indique s'il manque une opération.
- **Budget**
  - Le tableau mensuel par catégorie remplace les onglets Julien, Justine et Compte Joint.
  - Touchez un montant pour voir les opérations correspondantes.
- **Épargne**
  - Une fois par mois, utilisez **Saisir les valeurs du mois**. Les champs sont préremplis avec la dernière valeur : modifiez seulement ce qui a changé.
- **Réglages**
  - Vous y modifiez les comptes, les catégories et les opérations récurrentes.
  - Pensez à faire de temps en temps une **sauvegarde .json**. L'export **.csv** s'ouvre dans Excel.
- **Qui a modifié quoi** : chaque opération garde l'e-mail de la dernière personne qui l'a modifiée. Il s'affiche en bas de la fiche.

## Points relevés en reprenant l'Excel

- **Compte de Julien** : l'onglet Bilan affichait 4 203,22 €, mais la liste des mouvements donne 4 273,22 €, soit 70 € de plus. Dans l'onglet Julien, les dépenses sont calculées avec `ABS(SOMME.SI.ENS(...))`. En juin, la catégorie « Achats divers » est positive (+35 € reçus), et `ABS` l'a comptée comme une dépense de 35 € au lieu de -35 €, d'où l'écart de 70 €. L'appli utilise le vrai total des mouvements, 4 273,22 €. Le patrimoine total est donc 59 549,44 € au lieu de 59 479,44 €.
- **Rapprochement** : l'écart de 110,07 € avec la banque, déjà visible dans l'Excel (cellule I2 de « Suivi Julien »), apparaît sur l'accueil.
- **Électricité** : l'onglet masqué « ConsommationElectrique » (2020-2021) n'a pas été repris.

## Essayer sans Firebase

Ouvrez `index.html?demo=1`. Les données sont alors enregistrées seulement dans ce navigateur, ce qui est pratique pour découvrir l'appli avant la mise en route.
