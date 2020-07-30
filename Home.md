Welcome to the unified-codes (also referred to as 'universal drug codes') wiki!

This wiki is intended as a reference document/information hub for the unified-codes project (both for end-users and developers).
Our solution hasn't been deployed yet - but if you'd like to try it out, check out our quick start guide on the main page [here](https://github.com/openmsupply/unified-codes).

Note: the old `v1` universal drug codes server can still be found [here](https://sussol.github.io/universal-drug-codes-server/).

## System Overview/Design [TO COMPLETE]
<!-- This is quite high level - A diagram may be useful -->
* Data Service 
  * Backend database implemented using [Dgraph](https://dgraph.io/docs/)
  * GraphQL layer over the backend database, using [Apollo](https://www.apollographql.com/docs)
* Legacy API 
  * REST served by [Fastify](https://www.fastify.io/)
* Web UI 
  * [React](https://reactjs.org/docs)
* Authentication
  * Integration with an open ID compliant server, using JSON web tokens. Currently implemented using [Keycloak](https://www.keycloak.org/) as the authentication server (see the data-service sub-folder for the 'get-you-up-and-running' docker implementation)

## Development Tools/Resources
* [[Development Configurations|development-configurations]]

## API Docs
There are two APIs exposed (REST and GraphQL) which both provide access to universal codes data. See the below links for docs and sample requests. 
* Postman public documentation link:  https://documenter.getpostman.com/view/11696795/T1DpBxR9?version=latest
* Postman public collection link : https://www.getpostman.com/collections/cd36b9af86a19c4f1592
