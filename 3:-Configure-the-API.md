The next thing is the workhorse of out ES-Connector, the API.


Get the SHA256 fingerprint (used instead of the client cert):
```
openssl s_client -connect localhost:9200 -servername localhost -showcerts </dev/null 2>/dev/null | openssl x509 -fingerprint -sha256 -noout -in /dev/stdin
```