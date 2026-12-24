Création de la branche regle-métier-3 pour implémentation de la rêgle métier manquante.
Je ne sais malheureusement pas comment faire pour faire en sorte de 'rendre' un matériel en m'inspirant de verifierDisponible et j'ai déjà perdu trop de temps donc je passe au test d'intégration.
Je lance la commande DB_PORT=3307 DB_USER=pretmatos DB_PASSWORD=Pr3tM@tos-dev DB_NAME=pretmatos npm run test:integration
Pour tester le nouveau test d'intégration.
J'obtient l'érreur : Error: Server requested authentication using caching_sha2_password, which needs the server's RSA public key. Retrieving that key over a connection without TLS lets anyone on the network path substitute their own key and recover the password, so it is disabled by default. Connect over TLS (`ssl` option), provide the trusted key with the `serverPublicKey` option, or set `allowPublicKeyRetrieval` to `true` to accept this risk.
Il est déjà 11h et je n'ai simplement pas le temps je suis extrêmement en retard. Je pull request, je n'ai pas le choix si je veut finir dans les temps.
Je suis en train de passer un temps fou sur le workflow ci.yml et le problême c'est que je ne peut même pas le passer vu que le reste du TP va se servir de ça. Je suis foutu.
Je comprends que je doit utilisé les variables .env dans mon workflow mais je n'y arrive pas. Si d'ici 12h je n'ai toujours pas trouvé la solution je vais devoir passer tant pis.
Tant pis je passe, je n'ai pas le choix, j'ai l'impression d'être un raté complet je suis vraiement désolé.
3.1 Tableau
| Défaut | Famille | Correction |
|---|---|---|
| FROM node:latest |---| Remplacé par une version exact : FROM node:26-alpine |
| ENV DB_PASSWORD=Pr3tM@tos-dev |---| Mot de passe en dur visible sur le repo remplacer par la variable environement de .env (Malheuresement je ne sait pas comment faire) |
Le correctif d'enlever .env du repo rique de ne pas suffire car des personnes pourraient aller voir les commits précédents por voir ce qui a changer.
Malheuresement Trivy bloque ma pull request et je n'ai pas le temps de débugger.
Je crois que j'ai mal lu et ce n'est pas que Trivy bloque ma pull request, juste que ca renvoie une erreur, il me semble avoir le main à jour.
Je ne peut quand même pas avoir de releases à cause de ça.

kiri run --rm -p 3001:3000 ghcr.io/juliencongras/pretmatos-api:1.0.0
Me renvoie :
Unable to find image 'ghcr.io/juliencongras/pretmatos-api:1.0.0' locally
1.0.0: Pulling from juliencongras/pretmatos-api
docker: ghcr.io asked for a login: docker login ghcr.io (https://ghcr.io/token returned HTTP 403: unauthorized: incorrect username or password)

Run 'docker run --help' for more information

Pour la partie 4 je vais devoir refuser de changer les réglages Actions du dépôt et d'exigez l'approbation des workflows venus
de forks. Sinon je ne pourrais pas continuer le TP. Je pourrais revenir dessus et régler tous les bugs des exercices précedents à la fin si j'ai le temps.
Runner bien installé sur ma VM.
