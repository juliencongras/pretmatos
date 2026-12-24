Création de la branche regle-métier-3 pour implémentation de la rêgle métier manquante.
Je ne sais malheureusement pas comment faire pour faire en sorte de 'rendre' un matériel en m'inspirant de verifierDisponible et j'ai déjà perdu trop de temps donc je passe au test d'intégration.
Je lance la commande DB_PORT=3307 DB_USER=pretmatos DB_PASSWORD=Pr3tM@tos-dev DB_NAME=pretmatos npm run test:integration
Pour tester le nouveau test d'intégration.
J'obtient l'érreur : Error: Server requested authentication using caching_sha2_password, which needs the server's RSA public key. Retrieving that key over a connection without TLS lets anyone on the network path substitute their own key and recover the password, so it is disabled by default. Connect over TLS (`ssl` option), provide the trusted key with the `serverPublicKey` option, or set `allowPublicKeyRetrieval` to `true` to accept this risk.
Il est déjà 11h et je n'ai simplement pas le temps je suis extrêmement en retard et je ne vais pas prendre de pause à part pour manger et juste pour manger. Je pull request, je n'ai pas le choix si je veut finir dans les temps.
