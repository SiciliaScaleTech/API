# Sécurité de l'API

Ce document présente les mesures de sécurité de l'API de réseau social et les justifie. Il suit la liste OWASP API Security Top 10 (édition 2023), qui recense les risques les plus fréquents pour les API.

## Bilan OWASP API Security Top 10

| Risque | Concerne l'API ? | Mesures en place |
|---|---|---|
| API1 : autorisation défaillante au niveau des objets (BOLA) | Oui | Contrôle d'appartenance avant toute modification ou suppression (403). L'identité vient toujours du jeton, jamais de la requête. |
| API2 : authentification défaillante | Oui | Mots de passe hachés avec bcrypt, 8 caractères minimum. Jetons JWT signés, valables 1 heure. Message identique pour un email inconnu et un mauvais mot de passe. 10 tentatives de connexion par 15 minutes. |
| API3 : autorisation défaillante au niveau des propriétés | Oui | Seuls les champs attendus sont lus dans les requêtes. Les réponses ne contiennent que des champs choisis, jamais le mot de passe. |
| API4 : consommation de ressources sans limite | Oui | 300 requêtes par 15 minutes et par IP. Corps de requête limité à 10 Ko. Listes limitées à 20 publications ou 50 commentaires. |
| API5 : autorisation défaillante au niveau des fonctions | Non | L'API n'a pas de fonctions d'administration. Tous les membres ont les mêmes droits. |
| API6 : accès sans limite aux processus métier sensibles | En partie | L'inscription est limitée à 10 essais par 15 minutes, contre la création de comptes en masse. |
| API7 : falsification de requêtes côté serveur (SSRF) | Non | L'API n'appelle aucune adresse fournie par un utilisateur. |
| API8 : mauvaise configuration de sécurité | Oui | En-têtes de sécurité avec helmet. CORS limité au front-end. Erreurs sans détails techniques. Secrets dans `.env`, ignoré par Git et absent de l'image Docker. Le serveur refuse de démarrer sans `JWT_SECRET`. Base de données jamais exposée à l'extérieur. |
| API9 : mauvaise gestion de l'inventaire | Oui | Toutes les routes sont documentées (étape 10). Une seule version de l'API. |
| API10 : consommation non sécurisée d'API tierces | Non | L'API n'utilise aucune API externe. |

## Détail des mesures

### Mots de passe
- Hachés avec bcrypt (coût 12) dans un hook `pre('save')` du modèle `Utilisateur`. Le hachage est à sens unique : même en cas de vol de la base, les mots de passe ne peuvent pas être retrouvés.
- Un sel aléatoire est ajouté à chaque mot de passe : deux mots de passe identiques donnent deux empreintes différentes.
- Entre 8 et 72 caractères. Au-delà de 72 octets, bcrypt ignorerait la suite sans prévenir.
- Le champ est caché par défaut dans les recherches (`select: false`). Il n'est demandé qu'à la connexion.

### Jetons d'authentification (JWT)
- Signés avec une clé secrète de 128 caractères aléatoires, rangée dans `.env`.
- Ils ne contiennent que l'identifiant de l'utilisateur, car leur contenu est lisible par tous.
- Valables 1 heure. L'algorithme de signature est imposé à la vérification (`HS256`).
- Un middleware (`verifierJeton`) protège toutes les routes privées et répond 401 sans jeton valide.

### Contrôle des droits
- L'auteur d'une publication, d'un commentaire ou d'un like est toujours la personne du jeton.
- Modifier ou supprimer une publication ou un commentaire est réservé à son auteur (403 sinon).
- Les abonnements ne modifient que la liste de la personne connectée.

### Validation des entrées et injection NoSQL
- Chaque modèle a un schéma qui vérifie le type, la longueur et le format des données.
- Trois barrières contre l'injection NoSQL : contrôle du type des champs de connexion, typage des schémas, et option `sanitizeFilter` de Mongoose qui neutralise les opérateurs `$` reçus dans les recherches.
- Les identifiants reçus dans les adresses sont vérifiés avant toute recherche (404 s'ils sont mal formés).

### Limitation des requêtes
- 300 requêtes par 15 minutes et par IP sur toute l'API.
- 10 tentatives par 15 minutes pour la connexion et l'inscription, contre la force brute.
- Au-delà : réponse 429 et en-tête `Retry-After`.

### Configuration
- `helmet` ajoute des en-têtes de sécurité (Content-Security-Policy, X-Frame-Options, Strict-Transport-Security, X-Content-Type-Options) et supprime `X-Powered-By`.
- CORS n'autorise qu'une seule origine, celle du front-end, définie dans `.env`. Seulement les méthodes et en-têtes utilisés.
- Les erreurs renvoyées au client sont courtes et sans détails techniques. Le détail reste dans le terminal du serveur.

### Déploiement avec Docker
- **Aucun secret dans l'image** : `.env` et `.env.mongo` sont exclus par le fichier `.dockerignore`. Les secrets sont transmis aux conteneurs au démarrage seulement. Une image peut donc être partagée sans risque.
- **Base de données non exposée** : le service `mongo` n'a aucun port publié. Il n'est joignable que par l'API, sur le réseau privé créé par Docker Compose.
- **API publiée seulement en local** : le port 3000 n'est ouvert que sur `127.0.0.1`. Une ouverture sur Internet doit passer par un serveur web qui assure le HTTPS.
- **Conteneur sans droits d'administrateur** : l'API tourne avec l'utilisateur limité `node`, et non `root`.
- **Moindre privilège pour la base** : l'API utilise un compte dédié, limité à la lecture et à l'écriture sur sa seule base. Le compte administrateur n'est utilisé qu'au premier démarrage. Le conteneur MongoDB ne reçoit pas `JWT_SECRET`.
- **Versions fixées** : `node:26-alpine`, `mongo:9.0` et `package-lock.json`. Une mise à jour n'arrive jamais sans être choisie.
- **Fichiers secrets protégés** : `chmod 600` sur `.env` et `.env.mongo`, mots de passe générés aléatoirement avec OpenSSL.

## Risques connus et acceptés
- **Énumération à l'inscription** : la réponse 409 « Ce pseudo ou cet email est déjà utilisé » révèle qu'un email est inscrit. C'est un compromis courant pour aider l'utilisateur. Le risque est réduit par la limite de 10 essais par 15 minutes.
- **Révocation des jetons** : un jeton reste valable jusqu'à son expiration, même après une déconnexion. La durée courte (1 heure) limite ce risque.
- **Compteur de requêtes en mémoire** : il se remet à zéro au redémarrage du serveur. Avec plusieurs serveurs, il faudrait un stockage partagé.
- **HTTPS** : assuré par Render pour la version en ligne, avec redirection de `http://` vers `https://`. En local, l'API n'est ouverte que sur la machine elle-même.
- **Accès réseau à Atlas ouvert à toutes les adresses (`0.0.0.0/0`)** : l'offre gratuite de Render n'a pas d'adresse IP fixe. Compensé par un mot de passe long et aléatoire, des échanges toujours chiffrés (TLS) et un compte limité à `readWrite` sur la seule base `reseau_social`. Avec une offre payante, on n'autoriserait que les adresses de Render.
- **Compte administrateur Atlas conservé** : le compte créé automatiquement à l'inscription sur Atlas a tous les droits. L'API ne l'utilise pas. Le supprimer, ou lui donner un mot de passe que personne ne connaît, réduirait encore le risque.
- **Adresse IP derrière Docker ou un proxy** : avec Docker, l'API peut voir l'adresse du réseau Docker au lieu de celle du visiteur. Tous les visiteurs partageraient alors le même compteur de requêtes. En production, derrière un serveur web, il faudra configurer Express pour lire la vraie adresse (`trust proxy`). C'est fait sur Render avec la variable `TRUST_PROXY=1`.
