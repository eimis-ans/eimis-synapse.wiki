L'équipe d'EIMIS met à disposition des partenaires (éditeurs, GRADeS, ...) une instance d'un serveur Matrix afin qu'ils puissent réaliser leurs tests d'interopérabilité.

# Informations techniques
Ce serveur est basé sur synapse, l'implémentation de référence du backend Matrix. 

URL : https://matrix.preprod.eimis.incubateur.net/

Ce serveur contient : 
- un salon de discussion public : #federation_public:matrix.preprod.eimis.incubateur.net
- un salon de discussion privé accessible sur invitation (à demander par mail à l'équipe eimis): #federation_prive:matrix.preprod.eimis.incubateur.net 

# Limitations
- aucune donnée sur ce serveur n'est sauvegardée pour l'instant
- il n'y a pas de contrôle à la création des utilisateurs (pas de vérification de mail, ni de captcha, ...) donc ce serveur est accessible au public.  

:warning: Il faut donc faire attention à ne transmettre aucune donnée sensible. :warning:  
:warning: Ne fédérez pas votre serveur de production avec ce serveur de test, utilisez un serveur de développement ou de test. :warning:

# Mode d'emploi
Pour pouvoir tenter une fédération entre votre serveur de Messagerie Instantannée et le serveur de test Matrix, vous devez : 
- créer un utilisateur de test sur le serveur de test Matrix
- vérifier que votre serveur de MI est compatible avec le mécanisme de fédération
- Lancer depuis votre application de MI une discussion avec l'utilisateur précédemment créé

## Création d'un utilisateur de test sur le serveur de test Matrix
Procédure à suivre : [Créer un utilisateur sur le serveur de test](https://github.com/tchapgouv/eimis-synapse/wiki/Cr%C3%A9er-un-utilisateur-sur-le-serveur-de-test)

## Vérification de la compatibilité avec le mécanisme de fédération
- Si vous utilisez un serveur Synapse, suivez la [documentation officielle](https://matrix-org.github.io/synapse/latest/federate.html) pour mettre en place la fédération.  
Vous pourrez alors évaluer la capacité de votre serveur à se fédérer via le [testeur mis en place par Matrix](https://federationtester.matrix.org/).  
- Si vous n'utilisez pas un serveur synapse, reportez-vous à sa documentation.  
- Si vous utilisez un serveur basé sur protocole non compatible avec Matrix, vous devez au préalable : 
  - soit utiliser un des [bridges existants](https://matrix.org/bridges/) permettant la discussion entre votre protocole et le protocole matrix
  - soit développer vous-même ce bridge

## Lancer une discussion
