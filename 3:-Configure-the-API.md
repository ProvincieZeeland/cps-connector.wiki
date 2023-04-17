The next thing is the workhorse of our ES-Connector project, the API:

## Project structure
```
services
|       |-- api
|       |   |-- Dockerfile
|       |   |-- config
|       |   |   |-- es-config.json-example
|       |   |-- manage.py
|       |   |-- project
|       |   |   |-- __init__.py
|       |   |   |-- blueprints
|       |   |   |   |-- __init__.py
|       |   |   |   |-- elasticsearch.py
|       |   |   |   |-- general.py
|       |   |   |-- models
|       |   |   |   |-- __init__.py
|       |   |   |   |-- api_elasticsearch.py
|       |   |   |   |-- api_notify.py
|       |   |   |   |-- api_sharepoint.py
|       |   |   |   |-- api_token.py
|       |   |   |   |-- decorators.py
|       |   |   |   |-- utils.py
|       |   |   |-- templates
|       |   |       |-- index.html
|       |   |-- requirements.txt
|       |-- hub
|       |   |-- Dockerfile
|       |   |-- manage.py
|       |   |-- project
|       |   |   |-- __init__.py
|       |   |   |-- api_notify.py
|       |   |   |-- api_token.py
|       |   |   |-- decorators.py
|       |   |-- requirements.txt
|       |-- notify_mock
|           |-- Dockerfile
|           |-- manage.py
|           |-- project
|           |   |-- __init__.py
|           |-- requirements.txt
```

## Elasticsearch access
As you may have noticed in the Elasticsearch docker file we use authentication to access the Elastic resources, besides a username and a password we use a SHA256 footprint which we need to get from the Elastic container. If you're exposing port 9200 outside the Docker network use can use the following command:

```
openssl s_client -connect localhost:9200 -servername localhost -showcerts </dev/null 2>/dev/null | openssl x509 -fingerprint -sha256 -noout -in /dev/stdin
```

In our case we're exposing port 9200 only within the Docker network so you'll need to exec the earlier command within the container:
```
docker exec -it es-db /bin/bash
openssl s_client -connect localhost:9200 -servername localhost -showcerts </dev/null 2>/dev/null | openssl x509 -fingerprint -sha256 -noout -in /dev/stdin
```

## API config
The API has it's own config file; copy es-config.json-example to es-config.json and edit the using your favourite editor:

```
# User / password for accessing Elasticsearch (same as .env settings in elasticsearch repo)
ES_USER=
ES_PASSWORD=""

# SHA256 fingerprint for additional security when accessing Elasticsearch
ES_FINGERPRINT=""

# Docker network to use (should be a network configured in the Docker compose file)
ES_NETWORK=

# Our environment (eg dev, acc or empty for production)
ES_ENV_NAME=""
ES_ENV=""

# Sharepoint endpoint for fetching documents
SHAREPOINT_ENDPOINT=""

# Elasticsearch index (name of the mapping)
ES_INDEXNAME=
```

## Starting the API

