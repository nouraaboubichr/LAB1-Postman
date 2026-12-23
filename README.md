# LAB1 - Gestion Produits REST avec Postman

## 1. Contenu
- LAB1-Gestion-Produits-REST.postman_collection.json : 12 requêtes HTTP rangées en 6 dossiers, avec assertions.
- Demo-API-Env.postman_environment.json : variables baseUrl, productId et createdProductId.
- Rapport-LAB1-Postman.pdf : synthèse, observations mesurées et consignes de captures.
- resultats-curl.json : résultats des appels HTTP effectués avec cURL le 23/12/2026 (temps de réponse et JSON effectivement reçus).

## 2. Importer et exécuter
1. Décompresser l'archive.
2. Ouvrir Postman, cliquer sur Import et sélectionner les deux fichiers .json portant l'extension .postman_collection.json et .postman_environment.json.
3. Sélectionner l'environnement Demo API Env dans le sélecteur d'environnement.
4. Dans Collections, ouvrir LAB1 - Gestion Produits REST.
5. Ouvrir une requête et cliquer sur Send. Dans la réponse, consulter le statut, le Body et les résultats des tests.
6. Pour lancer l'ensemble, ouvrir le menu de la collection et choisir Run collection / Runner, sélectionner Demo API Env et démarrer.

Les scripts sont dans Scripts > Post-response (ou Tests dans une ancienne version).
La requête Ajouter un produit enregistre son ID dans createdProductId. Les requêtes PUT,
PATCH et DELETE utilisent productId = 1, qui existe sur le serveur : DummyJSON simule
les écritures, sans les conserver. Il ne faut donc pas ensuite interroger l'ID créé
comme s'il était réellement enregistré.

## 3. Captures à réaliser dans Postman
- Collection ouverte avec ses 6 dossiers et requêtes.
- GET /products?limit=5 : statut 200, Body JSON et résultats des tests.
- POST /products/add : Body raw JSON, statut 201 (ou 200), ID généré.
- PUT et PATCH : réponses avec prix modifié.
- DELETE : réponse isDeleted : true.
- GET /products/99999 : statut 404.
- Environnement Demo API Env : variable createdProductId après la requête POST.
- Runner : résultat de toutes les assertions, y compris le contrôle du délai.

Les résultats cURL sont réels, mais ils ne sont pas des captures d'écran de Postman.
Compléter le rapport PDF avec les captures réalisées sur votre poste pour le rendu.
Le test de durée (< 500 ms) peut échouer suivant la connexion ; ne pas changer le seuil
ni masquer un échec. La requête avec JSON malformé provoque volontairement une erreur 400.

## 4. Alternative terminal (Windows)
curl.exe -X GET "https://dummyjson.com/products?limit=5" -H "Accept: application/json"

## 5. Validation effectuée
Les 12 codes HTTP correspondent aux attentes avec cURL. Les scripts JavaScript ont
été vérifiés localement en exécutant leurs assertions sur les réponses cURL avec
une simulation minimale de l'interface pm : 25 assertions réussies et un contrôle
de délai échoué si la mesure dépasse 500 ms. L'exécution dans Postman reste à faire.
<img width="490" height="342" alt="image" src="https://github.com/user-attachments/assets/d294206f-7dd6-47a3-9ba3-e576fafe4a48" />
<img width="497" height="344" alt="image" src="https://github.com/user-attachments/assets/52f8a071-eee3-47c8-aef1-e3aae7f82772" />
<img width="491" height="333" alt="image" src="https://github.com/user-attachments/assets/c080be78-b657-4b42-9e6c-6774b8835206" />



