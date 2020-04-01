## Architecture
The In_Visible prototype was designed with the longevity and sustainability of the project in mind outlasting the development of the prototype. Therefore the technologies used were selected based on longevity, simplicity both in terms of progression,training and functionality. One of the goals of the prototype was to form the basis for future development and build a stable and powerful technological frame which can be extended on easily. 
The backend is build in style of a micro-service architecture consisting of (currently) three services. The service-dicovery with Spring Cloud's Eureka server forms the service registry for routing and load balancing. The web service (which is currently not yet active) is based on Spring Cloud's Web Gateway and works as the entrypoint for frontend-backend communication building a proxy recieving all requests, authorizing, authenticating and rerouting them. The database service holds the business logic and communication layer with the Mongo database via Spring Data.
  

## Technology
This project was build with Spring Boot and additional components from the Spring world. 
For communication with the database Spring Data is included as well as Spring Security for Authorization via Tokens.
Spring Cloud's Eureka Server is included for automatic load balancing. And allthough not used yet Spring Cloud's Gateway is included and the architecture is designed with the inclusion of the Spring Gateway in mind. 
The project relies on the plugins Lombok and Jackson and uses Swagger for documentation of APIs.

## CI/CD
As state of the art and vital part of the maintainability of the project continious deployment is a necessity not only in this software project. We decided to use [travis-ci](https://travis-ci.com/) with a docker-compose setup for our frontend and backend applications. Currently the mongoDB is part of the docker-compose orchestration of the backend (but has it's own yaml file) as we are still in a pre-production state but rather sooner than later this should be changed to the database running outside of the docker scope on the server. The docker-compose files for the backend services and the mongoDb can be found under the CI-directory in this repository ([CI directory](https://github.com/project-invisible/backend/tree/master/CI)). The docker setup holds no surprises and follows standards. We always push our newly build images to the projects docker-hub repository [invisibleproject](https://hub.docker.com/r/invisibleproject/in_visible) and pull them for deployment. This is summarized in the deployment shell script [deploy.sh](https://github.com/project-invisible/backend/blob/master/CI/deploy.sh) in the same directory which does the following steps in order to deploy a new version of the backend:
* ssh to the server
* build the docker files (currently service-discovery & database)
* push the images to docker hub
* copy the docker-compose file to the server
* restart the services via docker-compose up

## StartUp
For executing the Spring Boot commands navigate to the mikro-service directory you want to interact with.
The most important Spring Boot commands are:

* `mvn clean install` 
  - deletes everything installed and cleanly installs all dependencies again (also runs tests)
* `mvn package` 
  - build the executable .jar for the service (also runs tests)
* `mvn spring-boot:run`
  - runs the application as a service inside the command line

## Tests
If you want to run just the tests:

* `mvn test`

## Deployment
After a succesfully merged Pull Request on the master Travis automatically starts a new deployment and restarts the docker-compose.