Dans l'architecture de Matrix il existe un lien fort entre le serveur de messagerie Synapse et l'identifiant (MXID) des utilisateurs qu'il héberge. Ceci implique qu'en fonction de l'architecture qui sera choisit, un utilisateur physique pourra voir 1 ou plusieurs identifiants : 
- dans une architecture centralisée classique (1 seul serveur), chaque utilisateur ne possède qu'un seul identifiant
- dans une architecture fédérée (X serveurs opérés par X éditeurs), un utilisateur physique peut avoir de 1 à X identifiants différents.

L'équipe d'EIMIS est actuellement (fin 2023) en cours d'évaluation des avantages et inconvénients de ces 2 scénario, mais peut d'ores et déjà fournir aux éditeurs de Messageries Instantanées de Santé un arbres de décision sur les choix qu'ils auront à faire en terme d'implémentation de la solution EIMIS

# Scénario architecture (MXID unique)

<img class="r-stretch" src="https://nuage.pipobimbo.info/s/kXNwAP5dbCZC6AN/download/mermaid-diagram-2023-11-29-145615.png"/>

# Scénario architecture décentralisée (MXID multiples)

<img class="r-stretch" src="https://nuage.pipobimbo.info/s/k5trfEDjfizJcCe/download/mermaid-diagram-2023-11-29-145306.png"/>

# Synthèse des choix d'implémentation
Tous les choix d'implémentation qui ont été présentés dans les 2 schémas précédents peuvent être résumés dans le schéma suivant : 
<img class="r-stretch" src="https://lh3.googleusercontent.com/drive-viewer/AK7aPaCY4fXlc2mEqOaoZDYJHGBj5y93LhS7R9h5WlA7mEjk487Cb1h6tg4X3Z5ceObK8HJnC_hOcRCwoTU1JNFT5WqVE9jE=w1920-h448"/>