Docker files for running the services are located in [graphql-docker](https://github.com/chema0/mar/tree/main/graphql-docker), the main file is the `docker-compose.yml`:

```
version: "3.8"
services:
  mongo_db:
    restart: always
    image: mongo:5.0.6
    ports:
      - 27017:27017
    volumes:
      - "mar_data:${REPO_MAR}"
    networks:
      services-network:
        aliases:
          - mongo_db

  api:
    depends_on:
      - mongo_db
    build:
      context: "${REPO_MAR}/mar-api-graphql"
      dockerfile: "${REPO_MAR}/graphql-docker/Dockerfile"
    ports:
      - 8080:8080
    links:
      - mongo_db
    networks:
      services-network:
        aliases:
          - graphql-api

volumes:
  mar_data:
    external: true

networks:
  services-network:
    name: services-network
    driver: bridge
```

Here we build and run the main services of the application, as well as the volumes and network configuration for its correct behaviour. The steps are the following:

1. First we need to have compiled the mar project with Maven if we have not done it before (in the main folder of the project, **$REPO_MAR**):

```
mvn package

# Or do it without tests:
mvn -Dmaven.test.skip=true package
```

2. The previous step is not needed once we have the whole project compiled, just to refresh those modules prone to change. Once in the folder with docker configuration:

```
cd graphql-docker
./compile-modules.sh
```

3. Before running docker compose files, we create the needed volume (if we try to create the volume and already exists Docker assumes you want to re-use the existing volume and does not return an error):

```
docker volume create mar_data
```

4. Finally (these commands are used so much as to build and run for the first time as for restarting the services once created:

```
docker-compose build --no-cache
docker-compose up
```

## Analyse and persist models

In order to have some models to work with, we run the following script:

```
cd $REPO_MAR
./scripts/running/run-modelling-mongo.sh default
```

The param is the repository we want to analyse and store in Mongo database, if default is specified it prepares models from _repo-genmymodel-ecore_.