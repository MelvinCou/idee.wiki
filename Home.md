# Technologies utilisées

Pas de BDD.

Redis pour du cache et éviter de faire trop de requêtes aux autres API

Front : Typescript
- [Vue3 (framework JS)](https://vuejs.org/)
- [Pinia (cache pour Vue)](https://pinia.vuejs.org/)
- [TailwindCSS (framework CSS)](https://tailwindcss.com/)
- [Vite (serveur de développement)](https://vitejs.dev/)
- [Yarn (gestionnaire de paquets)](https://yarnpkg.com/)
- [Vuetify (bibliothèque de composants vue)](https://vuetifyjs.com/en/getting-started/wireframes/#examples)

Avantages du Typescript :
- Surcouche du Javascript pour ajouter du typage

Back : Golang
- [gin (framework web)](https://github.com/gin-gonic/gin)
- [swag (documentation Swagger)](https://github.com/swaggo/swag)

Avantages du Golang :
- Performances
- Compilation statique
- Bibliothèque standard riche
- Gestionnaire de paquets et outil de tests unitaires embarqués

Environnement de développement : [Devcontainers](https://containers.dev/)

Environnement de production : [Docker](https://www.docker.com/)