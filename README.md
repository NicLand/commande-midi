# Commande du midi

Petite application pour commander en quelques secondes un **panier-repas Eurest** (restaurant du CNRS Pessac), livré au **bâtiment BBS, campus Carreire**.

Vous choisissez la formule, le jour, la garniture et le dessert. L'application prépare le mail de commande pour l'adresse Compass, et il ne vous reste qu'à appuyer sur **Envoyer**.

👉 **Ouvrir l'application : https://nicland.github.io/commande-midi/**

---

## 1. Installer l'application sur votre téléphone

L'application ne passe pas par l'App Store ni le Play Store : c'est une page web qu'on ajoute à l'écran d'accueil, où elle a ensuite sa propre icône.

**iPhone (Safari)**
1. Ouvrez le lien ci-dessus dans **Safari**.
2. Touchez le bouton **Partager** (le carré avec une flèche vers le haut).
3. Choisissez **« Sur l'écran d'accueil »**, puis **Ajouter**.

**Android (Chrome)**
1. Ouvrez le lien ci-dessus dans **Chrome**.
2. Touchez le menu **⋮** en haut à droite.
3. Choisissez **« Ajouter à l'écran d'accueil »**, puis **Ajouter**.

## 2. Premier lancement : « Mes infos »

Au premier lancement, l'écran **Mes infos** s'ouvre. Vous ne le remplissez qu'une fois :

| Champ | Exemple |
|---|---|
| Prénom et nom | Camille Martin |
| Numéro de carte (badge) | le numéro de votre carte de restauration |
| Téléphone | 06 12 34 56 78 |
| Envoyer à | déjà rempli : `e311001@compass-group.fr` |

Touchez **Enregistrer**. Vous pourrez modifier ces informations à tout moment avec le bouton **Mes infos**, en haut à droite.

> 🔒 Ces informations restent **uniquement sur votre téléphone**. Elles ne sont envoyées nulle part, sauf dans le mail de commande que vous envoyez vous-même.

## 3. Passer une commande

1. **Quelle formule ?** Sandwich ou Grande salade.
2. **Pour quand ?** Aujourd'hui, demain ou le jour suivant. Le week-end est sauté automatiquement.
3. **Garniture** : les 3 choix du jour s'affichent selon la formule et le jour choisis. Pour la grande salade, une **salade végétarienne** est proposée tous les jours.
4. **Dessert au choix** : pâtisserie du jour, compote ou fruit de saison.
5. **Une précision ?** (facultatif) : par exemple « sans tomate ».
6. Vérifiez l'**aperçu du mail**, puis touchez **Envoyer par mail**.
7. Votre application Mail s'ouvre avec le mail déjà rempli : touchez **Envoyer**.

Si l'application Mail ne s'ouvre pas, le bouton **Copier** copie le mail complet (destinataire, objet et texte) pour le coller dans votre messagerie.

### Ce que contient chaque formule

Sandwich ou grande salade au choix, 1 sandwich fromage, 1 dessert au choix, 1 dessert lacté, 1 eau plate 50 cl, couverts et serviette.

## 4. Bon à savoir

- **Pré-commande la veille avant 15h30**, et le vendredi pour le lundi.
- **Livraison entre 11h30 et 13h00** au BBS.
- **Paiement le jour même avec votre badge** : le ticket de caisse est agrafé sur le sac.
- **Recharger sa carte** : bouton **« Recharger ma carte ↗ »** en haut de l'application, qui ouvre le site de rechargement Compass.

## 5. Mettre à jour l'application

Il n'y a rien à faire : l'application se met à jour toute seule à chaque ouverture.

Pour vérifier la version installée, faites défiler jusqu'en bas de l'écran : le numéro de version y est indiqué. Si vous ne voyez pas la dernière version :
- **fermez complètement l'application** (dans la liste des applications ouvertes), puis rouvrez-la ;
- attendez quelques minutes si la mise à jour vient d'être publiée.

> ⚠️ Si vous supprimez l'icône de l'écran d'accueil, vos informations (« Mes infos ») sont effacées. Il faudra les ressaisir.

## 6. Personnaliser le mail (facultatif)

Dans **Mes infos**, vous pouvez modifier l'objet et le texte du mail. Ces mots entre accolades sont remplacés automatiquement :

| Variable | Remplacée par |
|---|---|
| `{nom}` | votre prénom et nom |
| `{carte}` | votre numéro de carte |
| `{tel}` | votre téléphone |
| `{repas}` | sandwich / grande salade |
| `{garniture}` | la garniture choisie |
| `{dessert}` | le dessert choisi |
| `{date}` | la date, par exemple « jeudi 3 décembre » |
| `{jour}` | aujourd'hui / demain / le jour choisi |
| `{remarque}` | votre précision, si vous en avez écrit une |

Le bouton **Modèle par défaut** remet le texte d'origine.

## 7. Questions fréquentes

**Le lien « Recharger ma carte » s'ouvre dans l'application et non dans le navigateur.**
Fermez puis rouvrez l'application pour avoir la dernière version. Sur iPhone, l'ouverture dans Safari nécessite iOS 17 ou plus récent.

**Le bouton « Envoyer par mail » est grisé.**
Il manque un choix (formule, garniture ou dessert) ou une information dans « Mes infos ». Un encadré rouge au-dessus de l'aperçu indique ce qui manque.

**Le menu a changé.**
Les garnitures proviennent de la carte Eurest « Offre alimentaire agents CNRS » (actualisée en avril 2022). Si elle évolue, signalez-le pour que l'application soit mise à jour.

---

*Application maintenue par Nicolas Landrein (UMR MFP). L'historique des versions est en commentaire au début du fichier `index.html`.*
