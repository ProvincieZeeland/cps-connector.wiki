The next thing is the workhorse of our ES-Connector project, the API:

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
The API uses 2 config files, an .env file for with credentials / paths etc and a JSON file for app settings.

### Environment settings
Change your working directory to api and copy the file env-example to .env and open it in your favourite editor:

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

# Elasticsearch transaction index
ES_TRANSACTION_INDEXNAME=""

# Should we return the full JSON response 
ES_FULL_JSON_RESPONSE=1
```

### Application settings
Copy the services/api/config/es-config.json-example to es-config.json and edit the file using your favo editor.
The 0.1 version copied the file within the container, the 0.2 version uses a locally mapped path within the container:
```
./services/api-write/config:/data/config
```

* Access to the CRUD API methods are secured using a user and it's token and are sent using the bearer authorisation header in the format: ```<token>:<user>```. For now the tokens have no expiry, something for the next phase.

```
    "es-connector":
    {
        "tokens":
        {
            "demo-user" : "demo-token",
        }
    },
```

* After a successful create/update or delete action you might want to notify other systems about the change. In deze fase 1 / POC worden alleen de geconfigureerde url's aangeroepen met als params ```<action>/<objectid>```.
```
    "es-hub":
    {
        "subscribers":
        {
            "dummy":
            {
                "description"   : "Notify naar dummy",
                "endpoint"      : "dummy url",
                "method"        : "get",
                "auth"          : {"method" : "bearer",
                                   "value"  : "token:user"}
            },

            "another_dummy":
            {
                "description"   : "Notify naar another dummy",
                "endpoint"      : "dummy url",
                "method"        : "get",
                "auth"          : {"method" : "basic_auth",
                                   "value"  : {"user" : "user",
                                               "pass"   : "pass"}}
            },

        }
    },
```

* De API uses ported JSON data, the following schema is used to validate the JSON data.
```
    "cdn_schema":
    {
        "$schema"       : "https://json-schema.org/draft/2020-12/schema",
        "$id"           : "https://example.com/product.schema.json",
        "title"         : "CDN schema",
        "description"   : "CDN data voor Elasticsearch",
        "type"          : "object",
        "info"          : "https://json-schema.org/learn/getting-started-step-by-step",
        "properties": 
        {
            "ObjectId":
            {
                "description"   : "Unieke identifier",
                "type"          : "string"
            },
            
            "Metadata":
            {
                "type": "object",
                "properties": {
                                "MimeType" :
                                {
                                    "description"   : "Bestandtype",
                                    "type"          : "string"
                                },
                                
                                "FileName" :
                                {
                                    "description"   : "Bestandsnaam",
                                    "type"          : "string"
                                },
                                
                                "FileExtension":
                                {
                                    "description"   : "Bestandsextensie",
                                    "type"          : "string"
                                },
                                
                                "SourceCreatedOn" :
                                {
                                    "description"   : "Bron aanmaakdatum",
                                    "type"          : "string"
                                },
                                
                                "SourceModifiedOn" :
                                {
                                    "description"   : "Bron wijzigingsdatum",
                                    "type"          : "string"
                                },

                                "AdditionalMetadata":
                                {
                                    "type"          : "object",
                                    "properties":
                                    {
                                        "Author" :
                                        {
                                            "description"   : "Auteur",
                                            "type"          : "string"
                                        },            

                                        "Title" :
                                        {
                                            "description"   : "Titel",
                                            "type"          : "string"
                                        },            

                                        "DocumentType" :
                                        {
                                            "description"   : "Document type",
                                            "type"          : "string"
                                        },            

                                        "ZeesterDocumentType" :
                                        {
                                            "description"   : "Zeester document type",
                                            "type"          : "string"
                                        },            

                                        "ZeesterReference" :
                                        {
                                            "description"   : "Zeester referentie",
                                            "type"          : "string"
                                        },            

                                        "RetentionPeriod" :
                                        {
                                            "description"   : "Retentie periode",
                                            "type"          : "number"
                                        },            

                                        "Classification" :
                                        {
                                            "description"   : "Classificatie",
                                            "type"          : "string"
                                        },            

                                        "PublicationDate" :
                                        {
                                            "description"   : "Datum publicatie",
                                            "type"          : "string"
                                        },            

                                        "ArchiveDate" :
                                        {
                                            "description"   : "Datum archivering",
                                            "type"          : "string"
                                        }   
                                    },

                                    "required"  : ["Author", "Title", "DocumentType", "ZeesterDocumentType", "ZeesterReference", "RetentionPeriod",
                                                   "Classification", "PublicationDate", "ArchiveDate"]
                                }
                              }
            }                                    
        }    
    }

}

```

## Starting the API
As well as with the Elasticsearch containers we have different Docker compose files (this might need some work):

| Docker compose file  | Description |
| ------------- | ------------- |
| docker-compose-dev | Start api/hub/notifier containers in DEV mode |
| docker-compose | Start api/hub/notifier containers in mode specified in the .env file |
| docker-compose-prod | Start api/hub/notifier containers in PRODUCTION mode (no debugging / gunicorn as server) |

The ```docker-compose-prod``` file is an addition to the ```docker-compose``` file as it overrides settings.

```docker compose -f docker-compose-dev.yml up --build```

```
✔ Container es-notify-mock-dev  Created                                                                                                                                                                                              0.2s 
✔ Container es-hub-dev          Created                                                                                                                                                                                              0.2s 
✔ Container es-api-dev          Created                                                                                                                                                                                              0.2s 

Attaching to es-api-dev, es-hub-dev, es-notify-mock-dev

es-notify-mock-dev  |  * Serving Flask app 'project/__init__.py'
es-notify-mock-dev  |  * Debug mode: on
es-notify-mock-dev  | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
es-notify-mock-dev  |  * Running on all addresses (0.0.0.0)
es-notify-mock-dev  |  * Running on http://127.0.0.1:5002
es-notify-mock-dev  |  * Running on http://172.18.0.2:5002
es-notify-mock-dev  | Press CTRL+C to quit
es-notify-mock-dev  |  * Restarting with stat
es-hub-dev          |  * Serving Flask app 'project/__init__.py'
es-hub-dev          |  * Debug mode: on
es-hub-dev          | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
es-hub-dev          |  * Running on all addresses (0.0.0.0)
es-hub-dev          |  * Running on http://127.0.0.1:5001
es-hub-dev          |  * Running on http://172.18.0.4:5001
es-hub-dev          | Press CTRL+C to quit
es-hub-dev          |  * Restarting with stat
es-notify-mock-dev  |  * Debugger is active!
es-hub-dev          |  * Debugger is active!
es-api-dev          |  * Serving Flask app 'project/__init__.py'
es-api-dev          |  * Debug mode: on
es-api-dev          | WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
es-api-dev          |  * Running on all addresses (0.0.0.0)
es-api-dev          |  * Running on http://127.0.0.1:5000
es-api-dev          |  * Running on http://172.18.0.3:5000
es-api-dev          | Press CTRL+C to quit
es-api-dev          |  * Restarting with stat
es-api-dev          |  * Debugger is active!
```




