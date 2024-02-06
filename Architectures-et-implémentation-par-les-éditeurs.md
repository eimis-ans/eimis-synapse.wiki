Dans l'architecture de Matrix il existe un lien fort entre le serveur de messagerie Matrix et l'identifiant (MXID) des utilisateurs qu'il héberge. Ceci implique qu'en fonction de l'architecture qui sera choisie, un utilisateur physique pourra avoir 1 ou plusieurs identifiants :
 
- dans une architecture centralisée (1 seul serveur), chaque utilisateur ne possède qu'un seul identifiant
- dans une architecture fédérée (X serveurs opérés par X éditeurs), un utilisateur physique peut avoir de 1 à X identifiants différents.

L'équipe d'EIMIS est actuellement (fin 2023) en cours d'évaluation des avantages et inconvénients de ces 2 scénarios afin de choisir lequel sera utilisé.  

Cependant elle peut déjà fournir aux éditeurs de Messageries Instantanées de Santé les arbres de décision suivants concernant les choix qu'ils auront à faire en terme de mode de raccordement au réseau Matrix EIMIS

## Scénario architecture centralisée (MXID unique)

```mermaid
flowchart TD
    D[En tant qu'éditeur \n je veux me brancher à EIMIS \n dans une <b>architecture centralisée</b>]
    D --> F{Quel type de raccordement \n vais-je choisir?}
    F --> |bridge| G[le bridge doit être <b>opéré <a href='https://github.com/eimis-ans/eimis-synapse/wiki/Architectures-et-impl%C3%A9mentation-par-les-%C3%A9diteurs#bridge-op%C3%A9r%C3%A9-par-eimis'>par EIMIS</a></b>]
    F --> |client Matrix| K[client Matrix]    
    K{Ma solution est-elle  \n déjà basée sur Matrix?}
    K --> |oui| M[Je devrai utiliser \n un <a href='https://github.com/eimis-ans/eimis-synapse/wiki/Architectures-et-impl%C3%A9mentation-par-les-%C3%A9diteurs#client-matrix-multi-account-branch%C3%A9-sur-serveur-eimis'><b>client multi-account \n branché sur serveur EIMIS</b></a>]
    K --> |non| L[Je devrai utiliser \n un client \n <b><a href='https://github.com/eimis-ans/eimis-synapse/wiki/Architectures-et-impl%C3%A9mentation-par-les-%C3%A9diteurs#client-matrix-branch%C3%A9-sur-serveur-eimis'>branché sur serveur EIMIS</a></b>]
```

## Scénario architecture fédérée (MXID multiples)

```mermaid
flowchart TD
    O[En tant qu'éditeur \n je veux me brancher à EIMIS \n dans une <b>architecture décentralisée</b>]
    O --> A{Ma solution est-elle  \n déjà compatible avec le protocole Matrix \n et son principe de fédération?}
    A --> |oui| B
    B{Quel type de raccordement \n puis-je choisir?}
    B --> |Fédération Matrix| C[<a href='https://github.com/eimis-ans/eimis-synapse/wiki/Architectures-et-impl%C3%A9mentation-par-les-%C3%A9diteurs#f%C3%A9d%C3%A9ration-de-serveurs-matrix'>Je fédère mon serveur \n  Matrix avec celui d'EIMIS</a>]
    B --> |client Matrix| D[Je devrai utiliser \n un <a href='https://github.com/eimis-ans/eimis-synapse/wiki/Architectures-et-impl%C3%A9mentation-par-les-%C3%A9diteurs#client-matrix-multi-account-branch%C3%A9-sur-serveur-eimis'><b>client multi-account \n branché sur serveur EIMIS</b></a>]
    A --> |non| F   
    F{Quel type de raccordement \n puis-je choisir?}
    F --> |bridge| I[le bridge peut être opéré \n <a href='https://github.com/eimis-ans/eimis-synapse/wiki/Architectures-et-impl%C3%A9mentation-par-les-%C3%A9diteurs#bridge-op%C3%A9r%C3%A9-par-l%C3%A9diteur'>par moi</a>]
    F --> |client Matrix| J[Je devrai utiliser \n un client \n <b><a href='https://github.com/eimis-ans/eimis-synapse/wiki/Architectures-et-impl%C3%A9mentation-par-les-%C3%A9diteurs#client-matrix-branch%C3%A9-sur-serveur-eimis'>branché sur serveur EIMIS</a></b>]
```

# Synthèse des modes de raccordement

## Bridge opéré par EIMIS
![bridge opéré par EIMIS](./bridge_eimis.drawio.svg)  
L'éditeur développe un bridge et sa configuration, livre le tout à EIMIS pour être opéré sur son infrastructure.

Implications: 
- Le bridge devra être "certifié" par EIMIS pour être raccordé au serveur Matrix central
- A chaque modification du bridge par l'éditeur la nouvelle version devra être livrée à EIMIS avec sa configuration
- Le Bridge n'est pas un bridge Matrix standard et doit utiliser l'option [JWT](https://matrix-org.github.io/synapse/latest/jwt.html) de Synapse. Grâce au jeton récupéré on peut ensuite demandé un token valide pour n'importe quel utilisateur.
- Impact sur l'architecture de la solution éditeur et sur la certification HDS
- Impact sur l'UI : dans les conversations EIMIS seules les fonctionnalités prises en charge par le bridge soient affichées

## Bridge opéré par l'éditeur

![bridge opéré par éditeur](./bridge_editor.drawio.svg)  

L'éditeur développe un bridge et sa configuration.  
Il opère ce bridge ainsi que le serveur Matrix auquel il est rattaché.  
Le serveur Matrix de l'éditeur est fédéré avec le serveur Matrix d'EIMIS.
[Détails sur l’implémentation d'un bridge Matrix](https://github.com/eimis-ans/eimis-synapse/wiki/D%C3%A9velopper-un-bridge-entre-une-MIS-et-Matrix). Example de [déploiement d'un bridge libre pour teams](https://github.com/eimis-ans/eimis-synapse/wiki/Proc%C3%A9dure-d'activation-du-bridge-Teams-open-source)

Implications:
- Bridge standard
- Impact potentiel sur l'architecture de la solution éditeur et sur la certification HDS
- Intégration de la brique de réconciliation des comptes (module Matrix + sdk forkés pas eimis)
- Impact sur l'UI : dans les conversations EIMIS seules les fonctionnalités prises en charge par le bridge soient affichées

## Client Matrix branché sur serveur EIMIS

![Client branché sur synapse EIMIS](./client_eimis.drawio.svg)  
L'éditeur intègre dans son application un client Matrix.

Implications:
- Impact sur l'UI de la solution éditeur
- Intégration de la brique de réconciliation des comptes (sdk forkés pas eimis)

## Client Matrix multi-account branché sur serveur EIMIS

![Client multi-account branché sur synapse EIMIS](./client_multiaccount_eimis.drawio.svg)  
L'éditeur développe une fonctionnalité de type multi-comptes sur son client actuel de façon à pouvoir se connecter soit à son serveur Matrix, soit au serveur Matrix d'EIMIS.

Implications:
- Impact sur l'UI de la solution éditeur
- Intégration de la brique de réconciliation des comptes (sdk forkés pas eimis)

## Fédération de serveurs Matrix

![Fédération de serveurs Matrix](./matrix_federation.drawio.svg)  
L'éditeur fédère son serveur Matrix avec celui d'EIMIS et voici [les détails](https://github.com/eimis-ans/eimis-synapse/wiki/Serveur-EIMIS-d%C3%A9di%C3%A9-aux-tests-des-partenaires)

Implications:
- Intégration de la brique de réconciliation des comptes (module Matrix + sdk forkés pas eimis)