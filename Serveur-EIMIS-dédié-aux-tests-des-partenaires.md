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

# Documentation
## Synapse
La documentation du serveur synapse : https://matrix-org.github.io/synapse/latest/setup/installation.html
## Fédération
La configuration du serveur synapse pour faire fonctionner la fédération : https://matrix-org.github.io/synapse/latest/federate.html
