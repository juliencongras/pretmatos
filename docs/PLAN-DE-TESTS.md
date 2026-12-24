| Route ou règle | Test unitaire ? | Test d'intégration ? | Commentaire |
|---|---|---|---|
| GET /api/health | Oui | Non | Ce test doit pouvoir récuperer la version de l'application |
| GET /api/materiels | Oui | Non | Ce test doit pouvoir retourner le matériel |
| Prête un matériel disponible -> 201 | Oui | Non | Ce test renvoie un matériel si il est disponible |
| Emprunteur vide -> 400 | Oui | Non | Ce test renvoi une erreur 400 si le champ emprunteur est vide |
| Refuse un matériel déjà prêté -> 409 | Oui | Non | Ce test renvoi une erreur 409 si le matériel est déjà emprunté |
| Refuse un matériel inexistant -> 404 | Oui | Non | Ce test renvoi une erreur 404 si le matériel n'existe pas |
| Enregistre le retour, et le matériel redevient disponible | Non | Oui | Ce test rend d'abord un matériel sur la route retour (doit avoir une réponse 200), puis vérifie que le matériel est disponible dans la route materiels |
| Refuse un prêt inexistant -> 404 | Oui | Non | Si le pret n'existe pas et qu'on essaie de le retourner le test doit renvoyer l'érreur 404 |
| Renvoie le nom sans les espaces autour | Oui | Non | Ce test enlève les espaces autour du nom d'un emprunteur |
| Refuse un nom vide -> 400 | Oui | Non | Ce test renvoie une erreur 400 si le nom de l'emprunteur est vide |
| Refuse un nom absent | Oui | Non | Ce test renvoie une erreur si l'emprunteur n'est pas defini |
| Refuse un nom de plus de 80 caractères | Oui | Non | Ce test renvoie une erreur si le nom de l'emprunteur à plus de 80 caractères |
| Accepte un entier positif, même en texte | Oui | Non | validerId() doit pouvoir reconnaitre des nombres même si ils sont sous forme de strings |
| Refuse zéro, un négatif ou un texte | Oui | Non | validerId() ne doit pas accépter 0, un nombre négatif, ou du texte qui n'est pas un nombre positif supérieur à zéro |
| Laisse passer un matériel disponible | Oui | Non | Si le matériel est disponible, ne doit pas renvoyer d'érreur |
| Refuse un matériel déjà prêté -> 409 | Oui | Non | Si le matériel est indisponible, doit renvoyer une érreur 409 |
| Refuse un matériel inexistant -> 404 | Oui | Non | Si le matériel est inexistant, doit renvoyer une érreur 404 |
| Liste le matériel du jeu de données, tout disponible | Oui | Non | Doit lister les matériels |
| Enregistre un prêt et rend le matériel indisponible | Non | Oui | Enregistre d'abord un prêt puis vérifie que le matériel est indisponible |
| Refuse de prêter un matériel déjà prêté -> 409 | Oui | Non | Renvoie une érreur 409 si le matériel est déjà prêté |
| Enregistre le retour : le matériel redevient disponible | Non | Oui | Enregistre d'abord un retour puis vérifie que le matériel est disponible |

Ce qui n'est pas testé :
Tester ce qui ce passe si le nom de l'emprunteur est un nombre.
Est ce que validerId() accepte les opérations ? Est ce que 0+3 serait valide ?
Faire un full test d'intégration ou une personne fait le parcours complet d'emprunter du matériel et de le retourner.
Recette manuelle sur le staging :
Je vérifierai que la version de l'application soit correcte, que l'application peut être naviguer au clavier et que la parcours complet de l'application est possible.

un prêt déjà rendu ne peut pas être rendu une seconde fois (code 409).