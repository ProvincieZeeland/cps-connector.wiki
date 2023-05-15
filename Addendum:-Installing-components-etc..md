## Installation Docker
Can write a lot about it but I think Digital Ocean did a great job on this one: [Digital Ocean: Install Docker on Ubuntu 22.x](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04)

## Docker logrotation
In order to prevent logs filling up your container space we added logrotation for both the containers as well as the daemon.

**Daemon**
```
nano /etc/docker/daemon.json

{
  "log-driver": "json-file",
  "log-opts":
  {
    "max-size": "250m",
    "max-file": "3"
  }
}
```

And restart the daemon (as root / sudo): ```systemctl restart docker```

## Containers
We solved this within the services entries in the Docker file, for example:

```
services:

  nginx:
     logging:
      driver: "json-file"
      options:
        max-file: 5
        max-size: 15m  
```







