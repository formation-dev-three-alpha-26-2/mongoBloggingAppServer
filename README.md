# Blog API – MongoDB & Express

Tu vas construire une **API REST de blogging** avec Node.js, Express et MongoDB.

Ton API permettra de gérer des utilisateurs, des articles (*posts*) et des commentaires (*comments*).

L'objectif est de mettre en pratique l'architecture MVC, les opérations CRUD, la gestion des relations entre plusieurs collections MongoDB et les fonctionnalités avancées de Mongoose.

## Démarrer l'application

- `npm install`
- `npm start`

---

# Back-end

En utilisant le code existant dans `server/`, suis les étapes ci-dessous pour construire ton API de blogging.

## 1. Gestion des utilisateurs (Users)

Un utilisateur possède les propriétés suivantes :

- `username` : une chaîne de caractères (obligatoire).
- `email` : une chaîne de caractères (obligatoire).
- `imageUrl` : une chaîne de caractères (facultative).

| URL | Verbe HTTP | Body de la requête | Résultat |
| :---: | :---: | :---: | :--- |
| `/api/user` | POST | JSON | Crée un utilisateur et retourne l'utilisateur créé. |
| `/api/user` | GET | Vide | Retourne la liste de tous les utilisateurs. |
| `/api/user/:id` | GET | Vide | Retourne un utilisateur correspondant à son ID. |

### Travail à réaliser

- [ ] Créer un modèle `User` dans `models/User.js`.
- [ ] Définir les propriétés du modèle.
- [ ] Créer un contrôleur dans `controllers/userController.js`.
- [ ] Implémenter les trois opérations demandées.
- [ ] Créer un router dans `routes/userRouter.js`.
- [ ] Importer et utiliser le router dans `server.js`.

## 2. Gestion des articles (Posts)

Un article possède les propriétés suivantes :

- `title` : une chaîne de caractères (obligatoire).
- `content` : une chaîne de caractères.
- `imageUrl` : une chaîne de caractères (facultative).
- `author` : une référence vers un utilisateur.

| URL | Verbe HTTP | Body de la requête | Résultat |
| :---: | :---: | :---: | :--- |
| `/api/post` | POST | JSON | Crée un article et retourne l'article créé. |
| `/api/post` | GET | Vide | Retourne la liste de tous les articles. |
| `/api/post/:id` | GET | Vide | Retourne un article correspondant à son ID. |
| `/api/post/:id` | PUT | JSON | Modifie un article et retourne l'article mis à jour. |
| `/api/post/:id` | DELETE | Vide | Supprime un article et retourne un message de confirmation. |

### Travail à réaliser

- [ ] Créer un modèle `Post` dans `models/Post.js`.
- [ ] Définir les propriétés de l'article.
- [ ] Associer chaque article à un utilisateur à l'aide d'une référence Mongoose (`ObjectId` et `ref`).
- [ ] Créer un contrôleur dans `controllers/postController.js`.
- [ ] Implémenter les cinq opérations CRUD.
- [ ] Créer un router dans `routes/postRouter.js`.
- [ ] Importer et utiliser le router dans `server.js`.

### Nouvelle fonctionnalité : récupérer les informations de l'auteur

Lorsqu'on récupère un article, on souhaite afficher les informations de son auteur (username et email), et non uniquement son ID.

- [ ] Utiliser la méthode `populate()` de Mongoose pour récupérer les informations de l'auteur.
- [ ] Tester cette fonctionnalité avec Postman.

## 3. Gestion des commentaires (Comments)

Un commentaire possède les propriétés suivantes :

- `content` : une chaîne de caractères (obligatoire).
- `post` : une référence vers l'article concerné.
- `author` : une référence vers l'utilisateur qui a écrit le commentaire.

| URL | Verbe HTTP | Body de la requête | Résultat |
| :---: | :---: | :---: | :--- |
| `/api/comment` | POST | JSON | Crée un commentaire et retourne le commentaire créé. |
| `/api/comment/post/:postId` | GET | Vide | Retourne tous les commentaires d'un article. |
| `/api/comment/:id` | PUT | JSON | Modifie un commentaire et retourne le commentaire mis à jour. |
| `/api/comment/:id` | DELETE | Vide | Supprime un commentaire. |

### Travail à réaliser

- [ ] Créer un modèle `Comment` dans `models/Comment.js`.
- [ ] Définir les propriétés du modèle.
- [ ] Associer chaque commentaire à un article et à un utilisateur à l'aide de références Mongoose.
- [ ] Créer un contrôleur dans `controllers/commentController.js`.
- [ ] Implémenter les opérations demandées.
- [ ] Créer un router dans `routes/commentRouter.js`.
- [ ] Importer et utiliser le router dans `server.js`.
- [ ] Vérifier que l'article et l'utilisateur existent avant de créer un commentaire.

### Nouvelle fonctionnalité : récupérer les informations de l'auteur

Lorsqu'on récupère les commentaires d'un article, on souhaite également afficher les informations de leur auteur.

- [ ] Utiliser `populate()` pour récupérer les informations de l'auteur.
- [ ] Tester cette fonctionnalité avec Postman.

## 4. Suppression automatique des commentaires

Un article peut contenir plusieurs commentaires. Lorsqu'un article est supprimé, tous les commentaires associés à cet article doivent également être supprimés automatiquement.

**Exemple :**

Un article possède trois commentaires. Si cet article est supprimé, les trois commentaires doivent être supprimés de la base de données.

### Travail à réaliser

- [ ] Identifier les commentaires associés à l'article à supprimer.
- [ ] Utiliser une méthode Mongoose permettant de supprimer plusieurs documents.
- [ ] Supprimer tous les commentaires dont la propriété `post` correspond à l'ID de l'article.
- [ ] Supprimer ensuite l'article.
- [ ] Tester le fonctionnement avec Postman en vérifiant que les commentaires ont bien disparu de la base de données.

**Attention :** la suppression des commentaires doit être effectuée avant la suppression de l'article.

## 5. Recherche et filtrage des articles

On souhaite permettre aux utilisateurs de rechercher des articles à partir de leur titre.

### Travail à réaliser

- [ ] Ajouter une fonctionnalité de recherche en utilisant les paramètres de requête (`req.query`).
- [ ] Permettre de rechercher un article à partir d'un mot ou d'une partie de son titre.
- [ ] Utiliser les méthodes de recherche de Mongoose pour filtrer les résultats.

**Exemple :**

`GET /api/post?title=react`

Cette requête retourne les articles dont le titre contient le mot « react ».

## 6. Gestion des erreurs et validation

Afin de rendre l'API plus fiable, il faut gérer les situations où les données envoyées ne sont pas correctes.

### Travail à réaliser

- [ ] Vérifier les champs obligatoires avant de créer un document.
- [ ] Retourner un statut HTTP `400` lorsque les données envoyées sont invalides.
- [ ] Retourner un statut HTTP `404` lorsqu'un utilisateur, un article ou un commentaire n'existe pas.
- [ ] Gérer les identifiants MongoDB invalides.
- [ ] Retourner un statut HTTP `500` en cas d'erreur serveur.



**Bon travail !**