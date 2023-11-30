Dans l'architecture de Matrix il existe un lien fort entre le serveur de messagerie Synapse et l'identifiant (MXID) des utilisateurs qu'il héberge. Ceci implique qu'en fonction de l'architecture qui sera choisit, un utilisateur physique pourra voir 1 ou plusieurs identifiants : 
- dans une architecture centralisée classique (1 seul serveur), chaque utilisateur ne possède qu'un seul identifiant
- dans une architecture fédérée (X serveurs opérés par X éditeurs), un utilisateur physique peut avoir de 1 à X identifiants différents.

L'équipe d'EIMIS est actuellement (fin 2023) en cours d'évaluation des avantages et inconvénients de ces 2 scénario afin de prendre une décision. Cependant elle peut déjà fournir aux éditeurs de Messageries Instantanées de Santé les arbres de décision suivants concernant les choix qu'ils auront à faire en terme d'implémentation de la solution EIMIS

- Scénario architecture centralisée (MXID unique)

```mermaid
flowchart TD
    D[En tant qu'éditeur \n je veux me brancher à EIMIS \n dans une <b>architecture centralisée</b>]
    D --> F{Quel type de branchement \n vais-je choisir?}
    F --> |bridge| G[le bridge doit être <b>opéré par EIMIS</b>]
    F --> |client Matrix| K[client Matrix]    
    K{Ma solution est-elle  \n déjà basée sur Matrix?}
    K --> |oui| M[Je devrai utiliser \n un client multi-account \n <b>branché sur Synapse EIMIS</b>]
    K --> |non| L[Je devrai utiliser \n un client \n <b>branché sur Synapse EIMIS</b>]
```



- Scénario architecture fédérée (MXID multiples)

```mermaid
flowchart TD
    D[En tant qu'éditeur \n je veux me brancher à EIMIS \n dans une <b>architecture décentralisée</b>]
    D --> F{Quel type de branchement \n vais-je choisir?}
    F --> |bridge| G[le bridge peut être opéré \n par moi \n ou par EIMIS]
    F --> |client Matrix| K    
    K{Ma solution est-elle  \n déjà basée sur Matrix?}
    K --> |oui| M[Je pourrai utiliser \n un client simple \n ou un client multi-account]
    K --> |non| L[Je devrai utiliser \n un client \n <b>branché sur Synapse EIMIS</b>]
```

# Synthèse des choix d'implémentation
Tous les choix d'implémentation qui ont été présentés dans les 2 schémas précédents peuvent être résumés dans le schéma suivant :  
<img class="r-stretch" src="https://lh3.googleusercontent.com/drive-viewer/AK7aPaCY4fXlc2mEqOaoZDYJHGBj5y93LhS7R9h5WlA7mEjk487Cb1h6tg4X3Z5ceObK8HJnC_hOcRCwoTU1JNFT5WqVE9jE=w1920-h448"/>
## Bridge opéré par EIMIS
![bridge opéré par EIMIS](./bridge_eimis.drawio.svg)

## Bridge opéré par l'éditeur
![bridge opéré par éditeur](./bridge_editor.drawio.svg)

## Client Matrix branché sur Synapse EIMIS
![Client branché sur synapse EIMIS](./client_eimis.drawio.svg)



## Tous les autres choix
![choix d'implémentation](./choix_implementation.drawio.svg)