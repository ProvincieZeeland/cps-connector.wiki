The next thing is the workhorse of our ES-Connector project, the API.

If you're exposing port 9200 outside the Docker network you can use the following command to get the SHA256 fingerprint:
```
openssl s_client -connect localhost:9200 -servername localhost -showcerts </dev/null 2>/dev/null | openssl x509 -fingerprint -sha256 -noout -in /dev/stdin
```

Else you need to ssh into the Elasticcontainer:
```
docker exec -it es-db /bin/bash
openssl s_client -connect localhost:9200 -servername localhost -showcerts </dev/null 2>/dev/null | openssl x509 -fingerprint -sha256 -noout -in /dev/stdin
```