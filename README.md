# Suivi des commandes

Application de suivi des commandes en direct. Le serveur utilise Node.js, Express 5, TypeScript et JsonDB ; l'interface est en HTML/CSS/JavaScript sans framework. Les changements de commandes sont diffusés en SSE, sans polling.

## Lancement

Prérequis : Docker avec Docker Compose.

```sh
docker compose up --build -d
```

Ouvrir <http://localhost:3000>. Le service écoute sur le port 3000 et les données JsonDB sont conservées dans `./data/store.json` grâce au volume Docker.

Pour arrêter le service :

```sh
docker compose down
```

Pour lancer le serveur hors Docker, utiliser Node.js 18 ou plus :

```sh
npm ci
npm run build
npm start
```

## Règles métier

- Au démarrage, la boutique est initialisée avec trois produits et deux clients. Les données persistent dans JsonDB.
- Une commande nécessite un `userId`, un `productId` et une `quantity` entière positive. Le stock est débité à sa création.
- Une commande suit `preparing` → `shipped` → `delivered`, sans retour en arrière.
- Une commande en préparation peut être annulée. Elle est conservée avec le statut `cancelled` et le stock est restitué.
- Une commande expédiée est automatiquement marquée `delivered` 20 secondes après son expédition. L’échéance est conservée en base et rétablie après redémarrage.

## API REST

Les réponses des routes REST sont en JSON. Toute erreur REST renvoie un statut HTTP adapté et un objet `{ "error": "..." }`. Un corps JSON invalide renvoie `400`, un corps supérieur à 10 Ko `413` et un type de contenu ou encodage non pris en charge `415`. Une route `/api` inconnue renvoie `404`. Une erreur inattendue renvoie `500`.

| Méthode | Route | Description |
| --- | --- | --- |
| `GET` | `/api/users` | Liste les clients (`200`) |
| `GET` | `/api/products` | Liste les produits et leur stock (`200`) |
| `GET` | `/api/orders` | Liste les commandes (`200`) |
| `POST` | `/api/orders` | Crée une commande (`201`) |
| `PATCH` | `/api/orders/:orderId/status` | Avance une commande (`200`) |
| `POST` | `/api/orders/:orderId/cancel` | Annule une commande en préparation (`200`) |
| `GET` | `/api/events` | Flux SSE des changements de commandes (`200`) |

### `GET /api/users`

Retourne `200` et un tableau de clients.

### `GET /api/products`

Retourne `200` et un tableau de produits avec leur stock disponible.

### `GET /api/orders`

Retourne `200` et un tableau de commandes, y compris les commandes annulées.

### Créer une commande

`POST /api/orders` attend des identifiants et une quantité sous forme d'entiers positifs :

```http
POST /api/orders
Content-Type: application/json

{
  "userId": 1,
  "productId": 1,
  "quantity": 2
}
```

Réponse `201 Created` : objet commande avec son identifiant, son statut initial `preparing` et sa date `createdAt` au format ISO. Les champs absents, invalides ou non numériques répondent `400`, un client ou produit inexistant `404` et un stock insuffisant `409`.

### Faire avancer une commande

`PATCH /api/orders/:orderId/status` accepte uniquement l'identifiant positif d'une commande et le statut suivant autorisé :

```http
PATCH /api/orders/1/status
Content-Type: application/json

{ "status": "shipped" }
```

Réponse `200 OK` : commande mise à jour. Un identifiant ou statut invalide répond `400`, une commande inexistante `404` et une transition interdite répond `409`. L’expédition déclenche la livraison automatique après 20 secondes.

### Annuler une commande

`POST /api/orders/:orderId/cancel` attend l'identifiant positif d'une commande :

```http
POST /api/orders/1/cancel
```

Réponse `200 OK` : commande annulée. Un identifiant invalide répond `400`, une commande inexistante `404` et une commande qui n'est plus en préparation répond `409`. Le stock est rendu et la commande reste consultable avec le statut `cancelled`.

### Événements SSE

`GET /api/events` ouvre une réponse `200` de type `text/event-stream`. Un événement nommé `orders` est envoyé à la connexion avec l’état courant, puis à chaque changement de commande, y compris lors de la livraison automatique. Des commentaires de keep-alive sont envoyés toutes les 15 secondes ; le flux se ferme lorsque le client se déconnecte.
