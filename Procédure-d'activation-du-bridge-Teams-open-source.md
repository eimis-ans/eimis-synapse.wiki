Cette procédure sert à activer le lien entre le compte Matrix et le compte Microsoft Teams. 

Dans un même navigateur il faut :
* dans un premier onglet se connecter à [Teams](https://teams.microsoft.com/) avec un compte du tenant Contoso : 
* dans un deuxième onglet :  
se connecter à notre [instance matrix](https://element.preprod.eimis.incubateur.net/) avec votre compte puis
  * ouvrir une discussion avec le bot : @_teamspuppet_bot:matrix.preprod.eimis.incubateur.net
  * lui envoyer un premier texte quelconque pour que la discussion "s'active"
  * (optionnel) envoyer quelques commandes pour contrôler que le bot fonctionne correctement. Par exemple : "help" ou "listusers"
La discussion devrait alors ressembler à quelque chose comme ça : 
![image](https://github.com/eimis-ans/eimis-synapse/assets/6680053/8049ff77-e97d-41d8-bde6-b11a9d1c67c4)
* dans un troisième onglet connecter le [bridge MS Teams](https://bridgemsteams.preprod.eimis.incubateur.net) via l'adresse suivante :  https://bridgemsteams.preprod.eimis.incubateur.net/login
Si tout se passe bien, comme on est déjà connecté à Teams via le premier onglet (partage de session) la page affichée devrait donner les instructions suivantes
![image](https://github.com/eimis-ans/eimis-synapse/assets/6680053/65c46a3c-55ef-429e-9062-99f335a457f0)
* retourner dans l'onglet Matrix et 
  * transmettre au bot l'instruction fournie par l'écran précédent. Si le bridge fonctionne correctement, il doit indiquer qu'il a créé un lien et fournir l'ID de ce lien.
  * (optionnel) il peut être intéressant d'attendre quelques minutes (5 minutes max) et redemander au bot de lister les utilisateurs ("listusers"). Il devrait alors lister les conversations déjà ouvertes côté Teams et qu'il a répertorié. 
Si tout se passe bien, la page affichée devrait ressembler à ça : 
![image](https://github.com/eimis-ans/eimis-synapse/assets/6680053/2f263e2e-98a3-4692-9076-702174da8189)
Les discussions entre l'utilisateur sur Matrix et sur Teams peuvent alors commencer!



