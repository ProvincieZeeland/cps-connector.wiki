When Elasticsearch and Kibana are up-and-running, you should be able to access the Kibana logon page at localhost (or internal IP):5601. Credentials are as configured in the .env file (default user is elastic).

![Kibana login](https://user-images.githubusercontent.com/196572/231189733-e4a59689-f705-4a1b-80d8-8e5ea6defa47.png)

Click on the hamburger menu (top-left) and browse down to Management / Dev tools which shows a console. Some informative commands to start with:

**_get /_cluster/stats_** shows our 2 nodes, the cluster name and the number of documents.
```
{
  "_nodes": {
    "total": 2,
    "successful": 2,
    "failed": 0
  },
  "cluster_name": "es-cdn-cluster",
  "cluster_uuid": "bu2J4bVaRKm4mAJ1EAvekQ",
  "timestamp": 1681222398990,
  "status": "green",
  "indices": {
    "count": 19,
    "shards": {
      "total": 38,
      "primaries": 19,
      "replication": 1,
      "index": {
        "shards": {
          "min": 2,
          "max": 2,
          "avg": 2
        },
        "primaries": {
          "min": 1,
          "max": 1,
          "avg": 1
        },
        "replication": {
          "min": 1,
          "max": 1,
          "avg": 1
        }
      }
    },
    "docs": {
      "count": 922,
      "deleted": 275
    }
```

_**get /_cluster/health**_ shows the health of our cluster :-)
```
{
  "cluster_name": "es-cdn-cluster",
  "status": "green",
  "timed_out": false,
  "number_of_nodes": 2,
  "number_of_data_nodes": 2,
  "active_primary_shards": 19,
  "active_shards": 38,
  "relocating_shards": 0,
  "initializing_shards": 0,
  "unassigned_shards": 0,
  "delayed_unassigned_shards": 0,
  "number_of_pending_tasks": 0,
  "number_of_in_flight_fetch": 0,
  "task_max_waiting_in_queue_millis": 0,
  "active_shards_percent_as_number": 100
}
```

Elasticsearch is not like SOLR depending on static mappings but for this proof of concept we configured a static mapping (which will change for sure):

## 0.1
Note, this is the old 0.1 mapping. See below for v0.2**
```
PUT cdn_zeeland_acc
{
  "acknowledged": true,
  "shards_acknowledged": true,
  "index": "cdn_zeeland_acc"
}

PUT cdn_zeeland_acc/_mappings
{
    "properties" : 
    {
        "object_id":        {"type": "text"},
        "mime_type":        {"type": "text"},
        "filename":         {"type": "text"},
        "fileextension":    {"type": "text"},
        "created":          {"type" : "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
                             "ignore_malformed": true
                            },
        "modified":         {"type": "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
			     "ignore_malformed": true
                            },
        "source_created":   {"type": "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
			     "ignore_malformed": true  
                            },
        "source_modified":  {"type": "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
                             "ignore_malformed": true
                            },
        "content":          {"type": "text"},
        "document_metadata": 
        {
          "type": "nested",
          "properties":
          {
             "pages":           {"type": "integer"},
             "size":            {"type": "integer"},
             "crc":             {"type": "text"}
          }
        },        
        "metadata": 
        {
          "type": "nested",
          "properties":
          {
             "author":            {"type": "text"},
             "title":             {"type": "text"},
             "document_type":     {"type": "text"},
             "zeester_type":      {"type": "text"},
             "zeester_ref":       {"type": "text"},
             "retention":         {"type": "integer"},
             "classification":    {"type": "text"},
             "publication_date":  {"type": "date",
                                   "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
                                   "ignore_malformed": true
				  },
             "archive_date":      {"type": "date",
                                   "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",  
				   "ignore_malformed": true                                  
				  }
          }
        }
    }
}
```
## 0.2
```
PUT cdn_zeeland_acc_v2
PUT cdn_zeeland_acc_v2/_mappings
{
    "properties" : 
    {
        "object_id":        {"type": "keyword"},
        "created":          {"type" : "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
                             "ignore_malformed": true
                            },
        "modified":         {"type": "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
			                       "ignore_malformed": true
                            },
        "source_created":   {"type": "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
			                       "ignore_malformed": true  
                            },
        "source_modified":  {"type": "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
                             "ignore_malformed": true
                            },
        "publication_date": {"type": "date",
                             "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",
                             "ignore_malformed": true
                            },
        "archive_date":    {"type": "date",
                            "format" : "date_optional_time||strict_date_optional_time||yyyy-MM-dd'T'HH:mm:ss||yyyy-MM-dd HH:mm:ss||yyyy-MM-dd HH:mm:ss a||yyyy-MM-dd HH:mm:ss||M/dd/yyyy HH:mm:ss a||MM/dd/yyyy HH:mm:ss||MM/dd/yyyy HH:mm:ss a||yyyy-MM-dd||epoch_millis",  
				                    "ignore_malformed": true                                  
				                   },  
        "mime_type":        {"type": "text"},
        "filename":         {"type": "text"},
        "fileextension":    {"type": "keyword"},
        "content":          {"type": "text"},
        "author":           {"type": "text", "copy_to": "sayt_author"},
        "title":            {"type": "text", "copy_to": "sayt_title"},
        "document_type":    {"type": "keyword"},
        "zeester_type":     {"type": "keyword"},
        "zeester_ref":      {"type": "keyword"},
        "retention":        {"type": "integer"},
        "classification":   {"type": "keyword"},
        "sayt_title":       {"type": "search_as_you_type"},
        "sayt_author":      {"type": "search_as_you_type"},
        "document_metadata":{"type": "nested",
                             "properties": {"pages":           {"type": "integer"},
                                            "size":            {"type": "integer"},
                                            "crc":             {"type": "text"}
                                           }
                            }        
    
    }
}

POST cdn_zeeland_acc_v2/_close
PUT cdn_zeeland_acc_v2/_settings
{
  "analysis": 
  {
      "filter": {
        "ngram_filter": {
          "type": "edge_ngram",
          "min_gram": 2,
          "max_gram": 15
        }
      },
      "analyzer": {"ngram_analyzer":
                    {
                     "type": "custom",
                     "tokenizer": "standard",
                     "filter": ["lowercase", "ngram_filter"]
                    },
                   "standard_with_nl_stopwords":
                    {
                     "type":"standard",
                     "stopwords":"_dutch_"
                    }
      }
    }
}
POST cdn_zeeland_acc_v2/_open
```

## Transactions

To track changes etc, an additional mapping was added (remember the name of the mapping, you'll need it in the API config):

```
PUT cdn_zeeland_acc_transactions

PUT cdn_zeeland_acc_transactions/_mappings
{
  "properties":
  {
    "object_id"          : {"type" : "text"},
    "transaction_stamp"  : {"type" : "date", "format" : "epoch_millis"},
    "action_requested"   : {"type" : "text"},
    "http_response_code" : {"type": "integer"},
    "transaction_data"   : {"type" : "object", "enabled" :false}
  }
}
```

## Snapshots (backup)
The only reliable way to backup your Elastic data is using snapshots.

1] Set a path in the .env file to use for saving the snapshot files
```
SNAPSHOT_PATH="/data/elastic/shapshots/"
```

2] Add volume and configure environment in the docker compose file (for each data node)
```
volumes:
      - ${SNAPSHOT_PATH}:/usr/share/elasticsearch/snapshots

environment:
      - path.repo="/usr/share/elasticsearch/snapshots"
```

3] Restart the Elastic nodes and check path.repo setting using the Kibana dev console.
```
GET _nodes/?pretty
{
  "path": 
   {
     "logs": "/usr/share/elasticsearch/logs",
     "home": "/usr/share/elasticsearch",
     "repo": ["/usr/share/elasticsearch/snapshots"]  
   }
}
```

4] Register a snapshot using the path.repo value
```
PUT _snapshot/cdn_acc
{
  "type": "fs",
  "settings": 
  {
    "location": "/usr/share/elasticsearch/snapshots",
    "compress": true,
    "chunk_size": "10m"
  }
}

{
  "acknowledged": true
}
```

5] Manually create a snapshot for testing
```
PUT _snapshot/cdn_acc/20230512-2
{
  "indices": "cdn_zeeland_acc_v2",
  "ignore_unavailable": "true",
  "include_global_state": false,
  "partial": true
}
```

6] Request status 
```
GET _snapshot/cdn_acc/20230512-2/_status
```

7] Set automatic creation of a snapshot using SLM (Snapshot Lifecycle Management)
```
PUT _slm/policy/nightly-snapshots
{
  "schedule": "0 30 1 * * ?",       
  "name": "<nightly-snap-{now/d}>", 
  "repository": "cdn_acc",    
  "config": {
    "indices": "*",                 
    "include_global_state": true    
  },
  "retention": {                    
    "expire_after": "7d",
    "min_count": 5,
    "max_count": 50
  }
}
```
