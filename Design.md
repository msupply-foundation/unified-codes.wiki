## System Overview/Design [TO COMPLETE]
<!-- This is quite high level - A diagram may be useful -->
* Data Service 
  * Backend database implemented using [Dgraph](https://dgraph.io/docs/)
  * GraphQL layer over the backend database, using [Apollo Server](https://www.apollographql.com/docs)
* Legacy API 
  * REST served by [Fastify](https://www.fastify.io/)
* Web UI 
  * [React](https://reactjs.org/docs)
* Authentication
  * Integration with an open ID compliant server, using JSON web tokens. Currently implemented using [Keycloak](https://www.keycloak.org/) as the authentication server (see the [auth-service](https://github.com/openmsupply/unified-codes/tree/master/unified-codes/tools/scripts/keycloak) sub-folder for the 'get-you-up-and-running' docker implementation)