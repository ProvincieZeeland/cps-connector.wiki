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



Let's use this to setup some stuff:



