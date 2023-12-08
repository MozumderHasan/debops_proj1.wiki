### project Details:

*     Project Creation 
*     Github initialization 
*     Dockerize Application 
*     Docker Hot reloading for local development 
*     Use multistage build 
*     Separate credentials for local dev and production 
*     Local docker image 
*     Pull/push from the docker hub 
*     Log formatting (Configure logging in application) 
*     Add seeding data for the application 
*     Build a docker tool to wrap complex docker commands in a simpler format 
*     Bonus: List improvement scopes

### Explanation:

* First, choose a project in any language and framework. Must have at least these three components,
*     A frontend, backend, and a database
*     Create a Git repository and keep the codebase there. It would be better if you keep the frontend and backend in a separate directory inside the git repo.
*     Create a separate Dockerfile for the front end and the back end.
*     Implement multistage build in Dockerfile
*     Build the image to check if it is working properly
*     Write a docker-compose file to define the container runtime parameter. 
*     Create separate configuration files for local and production (VM) environments.
*     Pass the configuration files as env_file, environment, or as volumes (if the config file is in any format other than .env).
*     Push the image to your docker hub account
*     Implement log formatting so that generated logs are stored as a file inside a specified directory
*     Implement exporting database from the database server and use this dump file as a backup in case the DB server fails
*     Use any scripting language to wrap complex docker commands in one file. 