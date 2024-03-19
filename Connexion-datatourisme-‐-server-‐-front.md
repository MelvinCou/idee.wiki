# Datatourisme

Deux composants :

- Base de données Blazegraph, contient toutes les données
- Serveur php, met à disposition les données avec une API graphQL

Arborescence

```sh
database
├── app # Sources du serveur php, ne pas toucher
├── dataset
│   └── kb
│       ├── data
│       │   └── flux.rdf # Fichier contenant les données de datatourisme
│       └── RWStore.properties # Fichier de configuration de blazegraph, ne pas toucher
└── Dockerfile # Dockerfile pour lancer le serveur php avec docker-compose, ne pas toucher
```

# Server

Deux composants :

- Client graphQL qui intéroge le serveur php
- Serveur web classique

Arborescence

```sh
server
├── controllers # Dossier contenant les controllers des données
├── Dockerfile
├── docs # Dossier généré par la documentation Swagger
├── graphql # Dossier avec tout ce qui est en rapport avec graphQL
│   ├── client.go # Client sur serveur php
│   ├── generated.go  # Fichier généré par un outil cli, ne pas modifier. À réutiliser par les controllers
│   ├── genqlient.graphql # Requêtes graphQL à écrire
│   └── schema.graphql # Schéma des données mise à disposition par datatourisme, ne pas modifier
└── main.go # point d'entrée du programme
```

# Front

