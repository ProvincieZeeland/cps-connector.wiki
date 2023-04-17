The next thing is the workhorse of our ES-Connector project, the API.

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
|       |   |   `-- templates
|       |   |       |-- index.html
|       |   `-- requirements.txt
|       |-- hub
|       |   |-- Dockerfile
|       |   |-- manage.py
|       |   |-- project
|       |   |   |-- __init__.py
|       |   |   |-- api_notify.py
|       |   |   |-- api_token.py
|       |   |   |-- decorators.py
|       |   `-- requirements.txt
|       `-- notify_mock
|           |-- Dockerfile
|           |-- manage.py
|           |-- project
|           |   |-- __init__.py
|           |-- requirements.txt
```






If you're exposing port 9200 outside the Docker network you can use the following command to get the SHA256 fingerprint:
```
openssl s_client -connect localhost:9200 -servername localhost -showcerts </dev/null 2>/dev/null | openssl x509 -fingerprint -sha256 -noout -in /dev/stdin
```

Else you need to ssh into the Elasticcontainer:
```
docker exec -it es-db /bin/bash
openssl s_client -connect localhost:9200 -servername localhost -showcerts </dev/null 2>/dev/null | openssl x509 -fingerprint -sha256 -noout -in /dev/stdin
```