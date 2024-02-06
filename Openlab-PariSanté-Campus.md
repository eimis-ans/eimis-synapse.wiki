> 23 décembre 2023

## Gestion des comptes

**Deux paradigmes de la messagerie instantanée en santé :** 

- Réseau social d’entreprise :
    - c’est le modèle utilisé par la plupart des solutions proposées par les éditeurs
    - Les établissements de santé sont les clients et tiennent à conserver les données de leurs utilisateurs
    - Le modèle économique existe et est établi
- Réseau social de professionnels de santé
    - “le WhatsApp des professionnels de santé”
    - Les PS sont les clients la donnée leur est attachée tout au long de leur carrière
    - A du mal à exister car le modèle économique est incertain

> [!NOTE]
> EIMIS souhaite répondre à ce second besoin avec une messagerie instantanée sur laquelle chaque PS peut créer et gérer son compte tout au long de sa carrière, tout en donnant la possibilité aux éditeurs d’interopérer leurs solutions.

## Retours des éditeurs sur les modes de raccordement

- La solution fédérée propose plus de flexibilité de raccordement
- Pour l’instant, les éditeurs les plus engagés dans le projet EIMIS sont compatibles avec la centralisation
- Les éditeurs qui utilisent le protocole Matrix ne sont pas forcément contre le fait d'utiliser le serveur EIMIS (archi centralisée ➕➕)
- Plus de données sont nécessaires pour avoir une cartographie exhaustive de la position des différents éditeurs.

## Le chiffrement

Certains éditeurs qui utilisent le protocole Matrix estiment que la gestion des clés de chiffrement par les utilisateurs n’est pas acceptable d’un point de vue expérience utilisateur. Les messages sont donc stockés en clair en base de donnée.

- Les premières expérimentations impliquant des éditeurs seront majoritairement non chiffrées de bout en bout.
- D’autres expérimentations pourront avoir pour objet la gestion du chiffrement



## Fédération / multi MXID et UX

En parallèle nous avons présenté les investigations menées sur l'UX quand un utilisateur possède plusieurs comptes. Tout est détaillé ici : https://github.com/eimis-ans/synapse-auto-join-module/blob/main/docs/POC_report.md