L'équipe d'EIMIS met à disposition des partenaires (éditeurs, GRADeS, ...) une instance d'un serveur Matrix afin qu'ils puissent réaliser leurs tests d'interopérabilité.

# Informations techniques
Ce serveur est basé sur synapse, l'implémentation de référence du backend Matrix. 

URL : https://matrix.preprod.eimis.incubateur.net/_matrix/

Ce serveur contient : 
- un salon de discussion public `#public_federation:matrix.preprod.eimis.incubateur.net` joignable en cliquant sur ce lien :
https://matrix.to/#/#public_federation:matrix.preprod.eimis.incubateur.net
- un salon de discussion privé accessible sur invitation (à demander par mail à l'équipe eimis : [eimis@beta.gouv.fr](mailto:eimis@beta.gouv.fr)):  

# Limitations
Veuillez prendre en compte le limitations suivantes.
Ce serveur
- n'est adossé à aucune sauvegarde pour l'instant
- sera réinitialisé à chaque fin de sprint de l'équipe EIMIS.  
=> :warning: tous les échanges et données présentes sur ce serveur sont à considéré comme éphémères :warning:  
- est accessible à n'importe quelle personne pourvu qu'elle possède un email.
- n'est pas sur un hébergement de type HDS  
=> :warning: Il faut donc faire attention à ne transmettre aucune donnée sensible. :warning:  

:warning: Ne fédérez pas votre serveur de production avec ce serveur de test, utilisez un serveur de développement ou de test. :warning:

# Mode d'emploi
Pour pouvoir tenter une fédération entre votre serveur de Messagerie Instantannée (MI) et le serveur de test Matrix, vous devrez suivre les étapes décrites dans les 3 chapitres suivants.

## Créer votre utilisateur de test sur le serveur de Matrix Eimis
Procédure à suivre : [Créer un utilisateur sur le serveur de test Eimis](https://github.com/tchapgouv/eimis-synapse/wiki/Cr%C3%A9er-un-utilisateur-sur-le-serveur-de-test)

## Vérifier la compatibilité avec le mécanisme de fédération Matrix
- Si votre MI utilise un serveur Synapse, suivez la [documentation officielle](https://matrix-org.github.io/synapse/latest/federate.html) pour mettre en place la fédération.  
Vous pourrez alors évaluer la capacité de votre serveur à se fédérer via le [testeur mis en place par Matrix](https://federationtester.matrix.org/).  
- Si votre MI n'utilise pas un serveur synapse, reportez-vous à sa documentation.  
- Si votre MI utilise un serveur basé sur protocole non compatible avec Matrix, vous devez au préalable : 
  - soit utiliser un des [bridges existants](https://matrix.org/bridges/) permettant la discussion entre votre protocole et le protocole matrix
  - soit développer vous-même ce bridge

## Lancer une discussion depuis votre application de MI
Une fois que votre MI aura validé sa capacité à être fédérée vous pourrez retrouver l'utilisateur créé sur le serveur Matrix Eimis en le recherchant avec cette référence : 
@<nom d'utilisateur>:matrix.preprod.eimis.incubateur.net  
Par exemple, si l'utilisateur créé est "compte_test" alors il pourra être trouvé avec la référence :  
`@compte_test:matrix.preprod.eimis.incubateur.net`  
![image](https://user-images.githubusercontent.com/6680053/220411649-a1a70ba0-84de-4ca0-8d5f-ece44e8ca56e.png)  
une fois l'utilisateur trouvé, vous n'avez plus qu'à ouvrir la discussion avec lui.

Si vous avez réussi à établir une discussion entre votre utilisateur de test sur Matrix et un utilisateur sur votre MI,  
alors :tada: vous avez réussi à établir une fédération :tada: 