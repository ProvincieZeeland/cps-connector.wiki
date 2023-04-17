To use https for the transport on the local (development) environment as well as on the acceptance / production environment we use 2 proxy flavours:

## Local development
For local development with minimal requirements to security etc I decided to use [Caddy](https://caddyserver.com/). It even manages the self-signed certificates using LetsEncrypt but I decided to create my own (ran on OSX but should work on Ubuntu as well):

```
mkcert -install
mkdir -p certs
mkcert -cert-file certs/local.cert.pem -key-file certs/local.key.pem es-connector.local
```

The caddyfile should work out of the box:

```
(ssl_certs) {
	tls "/data/certs/local.cert.pem" "/data/certs/local.key.pem"
}

es-connector.local {
	import ssl_certs
	reverse_proxy es-api-dev:5000
}

:80 {
	respond /heartbeat 200
}

```

Just run ```docker compose up --build -d```

