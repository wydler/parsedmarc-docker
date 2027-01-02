# EPK (Elastic, parsedmarc, Kibana)
[![Docker Image Version (tag latest)](https://img.shields.io/docker/v/wydler/parsedmarc-app/latest)](https://hub.docker.com/r/wydler/parsedmarc-app) [![Docker Image Size (tag latest)](https://img.shields.io/docker/image-size/wydler/parsedmarc-app/latest)](https://hub.docker.com/r/wydler/parsedmarc-app) [![Docker Pulls](https://img.shields.io/docker/pulls/wydler/parsedmarc-app)](https://hub.docker.com/r/wydler/parsedmarc-app) [![Docker Stars](https://img.shields.io/docker/stars/wydler/parsedmarc-app)](https://hub.docker.com/r/wydler/parsedmarc-app)

## Overview
A Python package and CLI for parsing aggregate, forensic DMARC and TLS/MTA-STS reports,

This is a port of the native [parsedmarc application](https://github.com/domainaware/parsedmarc) into docker images.


## Requirements
* Docker & Docker Compose V2
* SSH/Terminal access (able to install commands/functions if non-existent)


## Docker installieren, fertige Images herunterladen und parsedmarc konfigurieren
1. This script will install docker and containerd:
  ```
  curl https://raw.githubusercontent.com/wydler/parsedmarc-docker/master/misc/02-docker.io-installation.sh | bash
  ```
2. For IPv6 support, edit the Docker daemon configuration file, located at /etc/docker/daemon.json. Configure the following parameters and run `systemctl restart docker.service` to restart docker:
  ```
  {
    "experimental": true,
    "ip6tables": true
  }
  ```
3. Clone the repository to the correct folder for docker container:
  ```
  git clone https://github.com/wydler/parsedmarc-docker.git /opt/containers/parsedmarc-docker
  git -C /opt/containers/parsedmarc-docker checkout $(git -C /opt/containers/parsedmarc-docker tag | tail -1)
  ```
4. Change the ownership for the elasticsearch data directory:
  ```
  sudo chown -R 1000:root /opt/containers/parsedmarc-docker/data/elasticsearch/
  ```
5. Create the .env file with random passwords:
  ```
  /bin/bash /opt/containers/parsedmarc-docker/setup-epk.sh
  ```
6. Editing `/opt/containers/parsedmarc-docker/.env` and set your parameters and data. Any change requires an restart of the containers.
7. Editing `/opt/containers/parsedmarc-docker/docker-compose.yml` and set your parameters for the application if required.
8. Download and start the prebuilt container images:
  ```
  docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml pull
  docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml up -d
  ```
9. Don't forget to test that the application works successfully (e.g. http(s)://IP-address or FQDN).


## Update the application
1. When a new release is available, update the repository:
  ```
  cd /opt/containers/parsedmarc-docker
  git fetch
  git checkout $(git tag | tail -1)
  ```
2. Verify that `DH_CONTAINER_TAG` in `/opt/containers/parsedmarc-docker/.env` selects the intended prebuilt image release.
3. Pull and recreate the prebuilt images:
  ```
  docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml pull
  docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml up -d
  ```


## Upgrade Elasticsearch and Kibana

Elasticsearch and Kibana must always use the same major and minor version.
This repository currently uses Elasticsearch and Kibana `9.5.9`.
All components are provided as prebuilt images; no local Docker build is required.
Elasticsearch and Kibana use the image tag configured by `DH_CONTAINER_TAG` in `.env`.

Before a major upgrade:
1. Stop the stack and create a complete backup of `data/elasticsearch/`.
2. Export all Kibana saved objects.
3. Confirm that `_cluster/health` is green and that `_migration/deprecations` reports no blocking issues.
4. Use the latest available 8.x release first when upgrading from an older 8.x installation.
5. Make sure the release/tag selected by `DH_CONTAINER_TAG` contains Elasticsearch and Kibana `9.5.9`.

Then pull and start Elasticsearch before Kibana:

```bash
docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml down
docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml pull elasticsearch kibana
docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml up -d elasticsearch
docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml logs -f elasticsearch
docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml up -d kibana
docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml up -d setup parsedmarc
```

Afterward, verify the cluster health, Kibana dashboards, new parsedmarc indices and the parsedmarc logs:

```bash
curl -u elastic:<password> http://localhost:9200/_cluster/health?pretty
docker compose -f /opt/containers/parsedmarc-docker/docker-compose.yml logs --tail=100 parsedmarc kibana elasticsearch
```
