# Datatourisme

![Infra schema](https://github.com/MelvinCou/idee/assets/113338357/5e817ff6-65e6-4870-a861-3fb2792be80c)

## Composants principaux

- Base de données Blazegraph, contient toutes les données
- Serveur php, met à disposition les données avec une API graphQL

## Arborescence

```sh
datatourisme
├── app # Sources du serveur php, ne pas toucher
├── dataset
│   └── kb
│       ├── data
│       │   └── flux.rdf # Fichier contenant les données de datatourisme
│       └── RWStore.properties # Fichier de configuration de blazegraph, ne pas toucher
└── Dockerfile # Dockerfile pour lancer le serveur php avec docker-compose, ne pas toucher
```

# Server

## Composants principaux

- Client graphQL qui intéroge le serveur php
- Serveur web classique

## Arborescence

```sh
server
├── controllers # Dossier contenant les controllers des données
├── Dockerfile
├── docs # Dossier généré par la documentation Swagger
├── graphql # Dossier avec tout ce qui est en rapport avec graphQL
│   ├── client.go # Client sur serveur php
│   ├── generated.go  # Fichier généré par un outil cli, ne pas modifier. À réutiliser par les controllers
│   ├── genqlient.graphql # Requêtes graphQL à écrire
│   └── schema.graphql # Schéma des données mis à disposition par datatourisme, ne pas modifier
└── main.go # point d'entrée du programme
```

## Process de dev

1. Tester avec postman :

![postman](https://github.com/MelvinCou/idee/assets/113338357/27462c0a-836d-4c7f-adc1-59e2e9837050)

Ressources :

- [Référence complète des champs disponibles](https://datatourisme.frama.io/api/#/api/reference)
- [Paramètres de requête (pagination, filtres...)](https://datatourisme.frama.io/api/#/api/arguments)

2. Créer une requête graphQL dans `graphql/genqlient.graphql` :

```graphql
query GetTotal {
  poi {
    total
  }
}

# Exemple avec des paramètres
query GetRdfType($type: String) {
  poi(filters: [
    {
        rdf_type: {
            _eq: $type
        }
      }
  ]) {
    results {
        rdf_type
    }
  }
}

# Exemple pour ne récupérer que ce qui se passe à Nantes
query GetNantes {
    poi(size: 100, filters: [
    {
        isLocatedAt: {
            schema_address: {
                hasAddressCity: {
                    rdfs_label: {
                        _text: "Nantes"
                    }
                }
            }
        }
    }
  ]) {
        results {
            isLocatedAt {
                schema_address {
                    hasAddressCity {
                        rdfs_label {
                            value
                            lang
                        }
                    }
                }
            }
        }
    }
}
```

Pour faire des requêtes paramétrées (filters, sort...), voir [la doc de la lib golang](https://github.com/Khan/genqlient/blob/main/docs/introduction.md).

3. Lancer la génération en code Golang :

```sh
genqlient
```

4. Réutiliser le code généré de `graphql/generated.go` dans un controller :

```go
package controllers

import (
	"net/http"
	"server/graphql"

	"github.com/gin-gonic/gin"
)

func Total(ctx *gin.Context) {
	r, err := graphql.GetTotal(ctx, graphql.Client) // méthode disponible dans graphql/generated.go
	if err != nil {
		ctx.JSON(http.StatusInternalServerError, ctx.Error(err))
	}
	ctx.JSON(http.StatusOK, r)
}
```

5. Générer la documentation Swagger pour pouvoir être réutilisé dans le front :

```sh
swag init
```

# Front

1. Mettre à jour le client pour les requêtes vers le back :

```sh
npm run swagger
```

2. Utiliser les fichiers générés du dossier `api` :

```vue
<script setup lang="ts">
import { Total } from "./api/Total";
import { ref } from "vue";
const api = new Total({
  baseUrl: import.meta.env.VITE_API_URL # Or app.config.globalProperties.$api_url
});
const total = ref();
const totalList = async () => {
  total.value = (await api.totalList()).data;
}
totalList();
</script>
```
