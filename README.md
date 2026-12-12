# 🎭 L'Imposteur — multijoueur à distance

Jeu de soirée pour 3 à 12 joueurs, chacun sur son téléphone, où qu'il soit.
Trois modes : **Mot secret**, **Dessin** (canvas partagé en direct) et **Qui a menti ?**
L'hôte crée une partie, partage le code ou le lien sur WhatsApp, et tout le monde rejoint.

## Lancer le jeu sur ton ordinateur (pour tester)

Il faut [Node.js](https://nodejs.org) installé. Puis, dans ce dossier :

```bash
npm install
npm start
```

Ouvre ensuite http://localhost:3000 dans ton navigateur.
Pour tester à plusieurs depuis le même ordinateur, ouvre plusieurs fenêtres
(ou une fenêtre normale + une fenêtre de navigation privée par joueur).

## Mettre le jeu en ligne gratuitement (Render)

Le jeu a besoin d'un petit serveur en ligne pour synchroniser les téléphones.
[Render](https://render.com) l'héberge gratuitement. Voici les étapes, une seule fois :

### 1. Créer un compte Render (gratuit)
1. Va sur https://render.com et clique sur **Get Started**.
2. Crée le compte avec ton adresse e-mail (ou avec un compte Google/GitHub si tu en as un).
3. Valide l'e-mail de confirmation si on te le demande.

### 2. Mettre le code du jeu sur GitHub
Render récupère le code depuis GitHub, il faut donc d'abord y déposer ce dossier :
1. Crée un compte gratuit sur https://github.com si tu n'en as pas.
2. Clique sur **New repository**, nomme-le par exemple `jeu-imposteur`, laisse-le en **Public** ou **Private**, puis **Create repository**.
3. Sur la page du nouveau dépôt, clique sur **uploading an existing file**.
4. Glisse-dépose **tout le contenu de ce dossier** (`server.js`, `data.js`, `package.json`, le dossier `public`…). 
   ⚠️ Ne dépose pas le dossier `node_modules` s'il existe : il est inutile et très lourd.
5. Clique sur **Commit changes**.

### 3. Créer le service sur Render
1. Sur Render, clique sur **New +** puis **Web Service**.
2. Connecte ton compte GitHub quand on te le propose, puis choisis le dépôt `jeu-imposteur`.
3. Renseigne :
   - **Name** : `jeu-imposteur` (ou ce que tu veux — ce sera dans l'adresse du site)
   - **Build Command** : `npm install`
   - **Start Command** : `npm start`
   - **Instance Type** : **Free**
4. Clique sur **Create Web Service** et attends quelques minutes que le déploiement se termine.
5. Render te donne une adresse du type `https://jeu-imposteur.onrender.com` : **c'est le lien de ton jeu !**
   Envoie-le sur WhatsApp à la famille, chacun clique et joue.

### Bon à savoir
- **Premier clic lent** : sur l'offre gratuite, le serveur « s'endort » quand personne ne joue.
  Le premier joueur qui ouvre le lien attend 30 à 60 secondes le réveil, ensuite tout est fluide.
  Astuce : ouvre le lien toi-même quelques minutes avant de lancer la partie.
- **Les parties vivent en mémoire** : si le serveur redémarre (mise à jour, longue inactivité),
  les parties en cours disparaissent. Il suffit d'en recréer une, ça prend dix secondes.
- **Mettre à jour le jeu** : remplace les fichiers sur GitHub, Render redéploie tout seul.
- Alternatives gratuites équivalentes : [Railway](https://railway.app), [Fly.io](https://fly.io).
  Le projet écoute sur le port fourni par l'hébergeur (`process.env.PORT`), rien à changer.

## Comment on joue

1. L'hôte clique **Créer une partie** et partage le code (ou le bouton WhatsApp).
2. Chacun rejoint avec le code et son prénom, depuis son téléphone.
3. L'hôte choisit le mode et lance la manche (option 2 imposteurs dès 8 joueurs).
4. **Mot secret** : tous voient le mot sauf l'imposteur (juste la catégorie).
   Chacun écrit un indice à tour de rôle, puis vote secret. Démasqué, l'imposteur
   peut deviner le mot pour un bonus.
5. **Dessin** : chacun ajoute un trait au dessin commun, en direct, deux tours de table, puis vote.
6. **Qui a menti ?** : tous répondent à la même question, sauf le menteur qui en reçoit
   une autre sans le savoir. Réponses affichées, puis vote.
7. Scores cumulés entre les manches. Si un joueur recharge la page, il retrouve sa place.
   L'hôte a un bouton « débloquer » si quelqu'un est absent pendant son tour.

## Technique

- Node.js + Express + Socket.IO, aucune base de données (parties en mémoire,
  nettoyées après 6 h d'inactivité).
- Le mot secret et l'identité de l'imposteur ne sont jamais envoyés aux téléphones
  qui ne doivent pas les connaître : chaque joueur reçoit un état personnalisé.
- Tests : `npm test` simule plusieurs joueurs et joue une manche complète de chaque mode.
