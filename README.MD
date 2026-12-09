SpamGuard

Présentation

SpamGuard est un projet d'application Android qui a pour but de détecter les SMS indésirables et les messages pouvant être frauduleux.

L'idée est de permettre à un utilisateur de vérifier un message afin de savoir s'il est normal ou s'il présente un risque.

Membres du groupe

- NDINGA ZANGUÉ FLORIAN
- PALISSON CHRISTIAN NOËL

Fonctionnement du projet

Le projet utilise Python pour entraîner un modèle capable de reconnaître les SMS indésirables. Une API permettra ensuite à l'application Android de communiquer avec ce modèle et de lui envoyer les messages à analyser.

Technologies utilisées

- Python
- Machine Learning
- FastAPI
- Java
- Android Studio
- Git et GitHub


Répartition du travail

NDINGA ZANGUÉ FLORIAN (RC)

- Préparation des données et entraînement du modèle.
- Développement de l'API.
- Partie historique de l'application.

PALISSON CHRISTIAN NOËL (RC)

- Communication entre l'application et l'API.
- Écran d'analyse des SMS.
- Écran présentant les informations du modèle.

État d'avancement

Projet en cours de réalisation.

## API hébergée

L'application utilise l'API HTTPS `https://spamguard.sikapal.org/` avec Retrofit.
Elle vérifie l'état du serveur à l'ouverture de l'écran d'analyse et au clic sur la pastille d'état.

Le tableau des routes, les tests d'erreur et les réponses aux questions sont disponibles dans [REPONSES.md](REPONSES.md).

## Questions de compréhension

1. Seule l'URL de base Retrofit change : les modèles Java décrivent le même contrat JSON et les couches Repository, ViewModel et interface continuent donc de traiter les mêmes types de données.
2. `10.0.2.2` est une adresse spéciale de l'émulateur Android Studio pour joindre l'ordinateur hôte; un téléphone réel ne l'utilise pas pour accéder au PC.
3. `onFailure` signale un échec de transport sans réponse HTTP exploitable (par exemple DNS ou réseau). Un statut 404 ou 422 est une réponse HTTP valide reçue dans `onResponse`, mais le serveur y signale une route ou des données invalides.
4. `network_security_config.xml` n'est plus nécessaire car l'application utilise HTTPS; la configuration spéciale ne servait qu'à autoriser le HTTP en clair pour l'API locale.