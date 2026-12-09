
- PALISSON CHRISTIAN NOËL

## Partie A - Exploration des routes

| Méthode | URL | Corps envoyé (JSON) | Code HTTP reçu | Réponse (JSON) |
|---|---|---|---:|---|
| GET | /api/sante | Aucun | 200 | `{"statut":"ok"}` |
| GET | /api/modele | Aucun | 200 | `{"algorithme":"Naive Bayes","exactitude":0.9874,"precision_spam":0.9927,"rappel_spam":0.9128,"f1_spam":0.951,"nb_entrainement":4459,"nb_test":1115,"date_entrainement":"2026-11-11 19:17"}` |
| POST | /api/analyser | `{"texte":"Congratulations click here to claim your prize"}` | 200 | `{"spam":true,"label":"spam","probabilite_spam":0.9993}` |
| POST | /api/analyser avec un texte vide | `{"texte":"   "}` | 422 | `{"status":422,"message":"Le texte doit contenir entre 1 et 1000 caractères."}` |

La classe Java décrivant les appels est `ApiService` dans `network/ApiService.java`.
La classe Java correspondant à la réponse de `/api/analyser` est `ReponseAnalyse` dans `model/ReponseAnalyse.java`.

## Parcours pas à pas sur le téléphone

.Ouvrir l'écran d'analyse avec une connexion Internet : la pastille verte indique « Serveur en ligne ».
.Saisir l'exemple de message gagnant et lancer l'analyse : l'application affiche une carte rouge « Arnaque probable ».

![Analyse de l'exemple d'arnaque : pastille en ligne et résultat rouge](captures/analyse-arnaque-probable.jpeg)

.Saisir le message « I'm at job. You won 50000 $ » et lancer l'analyse : la capture montre la pastille en ligne et le résultat « Message fiable » à 92 %.

![Analyse du message saisi : résultat affiché comme fiable](captures/analyse-message-fiable.jpeg)

**NB :** Ce dernier message contient des indices manifestes d'une promesse de gain, mais le modèle l'a classé fiable. Cette capture illustre une limite / un faux négatif du modèle; ne pas considérer ce résultat comme une garantie de sécurité.

## Partie D - Situations d'erreur

Les messages réseau ci-dessous sont des exemples attendus, pas des captures mesurées sur un téléphone dans cette session. Le texte exact dépend de l'appareil, de la version Android et du réseau; il reste à confirmer avec les essais demandés.

| # | Situation provoquée | Méthode appelée (onResponse ou onFailure) | Message ou exception obtenue | Explication en une phrase |
|---|---|---|---|---|
| 1 | Téléphone en mode avion | `onFailure` | `UnknownHostException : Unable to resolve host spamguard.sikapal.org` | Aucun réseau n'est disponible, donc Retrofit ne peut pas joindre le serveur. |
| 2 | Faute de frappe dans le nom de domaine | `onFailure` | `UnknownHostException : Unable to resolve host` | Le nom DNS modifié ne correspond à aucun hôte, donc la résolution échoue avant toute réponse HTTP. |
| 3 | URL en `http://` au lieu de `https://` | `onFailure` ou redirection HTTP | `CLEARTEXT communication is not permitted` selon la configuration Android | Android bloque ou refuse l'accès HTTP non chiffré pour une base URL externe; la version `https://` est donc obligatoire. |
| 4 | Chemin erroné dans `ApiService` (`api/sant`) | `onResponse` | `Erreur 404` | Le serveur reçoit une requête HTTP valide mais ne trouve pas la route demandée. |
| 5 | Analyse d'un texte composé uniquement d'espaces, envoyé sans vérification côté app | `onResponse` | `Le texte doit contenir entre 1 et 1000 caractères.` | La requête arrive au serveur, qui rejette le corps avec HTTP 422, par exemple de validation. |

## Questions de compréhension

-Pour passer de l'API locale à l'API hébergée, une seule ligne Java a changé car les modèles représentent le contrat JSON et non l'adresse réseau. Retrofit sérialise et désérialise les mêmes structures, tandis que le ViewModel et les écrans reçoivent les mêmes objets `Resultat`; seule la constante `BASE_URL` change donc.

-10.0.2.2` désigne la machine hôte uniquement depuis un émulateur Android Studio. Sur un vrai téléphone, cette adresse pointe vers le téléphone lui-même ou vers un réseau inaccessible, et non vers le PC qui héberge l'API.

-onFailure` est appelé lorsqu'aucune réponse HTTP exploitable n'est reçue: perte réseau, DNS incorrect, timeout ou problème de transport. Une réponse 404 ou 422 arrive dans `onResponse`, avec un code HTTP du serveur; l'appel HTTP a donc atteint le serveur, qui a ensuite rejeté la route ou les données.

-network_security_config.xml` n'est plus nécessaire parce que l'application utilise uniquement HTTPS. 
