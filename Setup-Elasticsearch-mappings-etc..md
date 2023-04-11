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





Let's use this to setup some stuff:



