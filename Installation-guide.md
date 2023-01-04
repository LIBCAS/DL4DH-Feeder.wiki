# Setup the environment

## Assumptions

Because the dependencies Kramerius and DL4DH Kramerius+ are required for the application, we assume, that you
already have urls for their APIs. For DL4DH Kramerius+ we also expect, that you have a secret for its API.

## Clone the source code

In a new environment for DL4DH Feeder application, you need to clone the source code. 
It is possible to download them from the [GitHub repository](https://github.com/LIBCAS/DL4DH-Feeder) 
or use git clone command (recommended for updates to newer versions of the application):

```bash
git clone https://github.com/LIBCAS/DL4DH-Feeder.git
```

## Environment variables

Whole environment will run as docker compose multi-container application. The configuration file for 
docker compose is a file `docker-compose.yml` but this file should not be modified (because of 
updating/pulling new changes of applcation). Your configuration of environment variables have to be 
inside a new file `docker-compose.override.yml`. You have to create this file with this content:

```yaml
version: '3.7'
services:
  db:
    environment:
      POSTGRES_PASSWORD: <DB_PASSWORD>
  keycloak:
    environment:
      KEYCLOAK_ADMIN: admin
      KEYCLOAK_ADMIN_PASSWORD: admin
  feeder:
    image: dl4dh-feeder-api
    environment:
      SPRING_DATASOURCE_PASSWORD: <DB_PASSWORD>
      KEYCLOAK_AUTH-SERVER-URL: <KEYCLOAK_URL>
      SYSTEM_KRAMERIUS_API: <KRAMERIUS_URL>
      SYSTEM_KRAMERIUS-PLUS_API: <KRAMERIUS_PLUS_URL>
      SYSTEM_KRAMERIUS-PLUS_SECRET: <KRAMERIUS_PLUS_SECRET>
  feederfe:
    build:
      args:
        REACT_APP_KEYCLOAK_URL: <KEYCLOAK_URL>
    image: dl4dh-feeder-web
volumes:
  feeder_db:
  solr_data:
```

Inside the new file are used these placeholders, that you have to replace with correct value:

| Placeholder             | Description                                                                                |
|-------------------------|--------------------------------------------------------------------------------------------|
| <DB_PASSWORD>           | Create your new uniq password for the database                                             |
| <KEYCLOAK_URL>          | Url to Keycloak, can be used `http://keycloak/` if you will use builtin Keycloak container |
| <KRAMERIUS_URL>         | Url to Kramerius Search API, e.g. https://www.ndk.cz/search                                |
| <KRAMERIUS_PLUS_URL>    | Url to DL4DH Kramerius+ API, e.g. https://dl4dh.inqool.cz/api                              |
| <KRAMERIUS_PLUS_SECRET> | DL4DH Kramerius+ API secret used for integration                                           |

## Keycloak realm



### Builtin Keycloak container

If you would like to use builtin Keycloak container, you will need to set new administrator 
password and expose its administration portal. You will need to extend the `docker-compose.override.yml` 
with this new `keycloak` section:

```yaml
...
services:
  keycloak:
    environment:
      KEYCLOAK_ADMIN_PASSWORD: <KEYCLOAK_ADMIN_PASSWORD>
    ports:
      - "<KEYCLOAK_PORT>:8080" 
...
```

Then you have to open a url `http://localhost:<KEYCLOAK_PORT>/` (replace placeholder `<KEYCLOAK_PORT`> 
with your own port) in your browser, log in as user `admin` with password used instead the placeholder 
`<KEYCLOAK_ADMIN_PASSWORD>`. Then you need to create a realm and a user as is described in the previous
section.