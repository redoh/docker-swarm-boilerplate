# 🐳 Docker Swarm Boilerplate

> Production-ready Docker Swarm stack for self-hosted infrastructure

## Features

- 🔀 **Traefik** reverse proxy with automatic SSL
- 📦 **Portainer** for visual cluster management  
- 📊 **Monitoring** with Prometheus + Grafana
- 🔐 **Secrets management** best practices
- 🚀 **One-command deploy** to any Swarm cluster

## Stack

```yaml
services: traefik, portainer, prometheus, grafana
networks: overlay with encryption
secrets: docker secrets (not env files)
```

## Usage

```bash
docker stack deploy -c docker-compose.yml mystack
```

## Author

[@redoh](https://github.com/redoh) — Engineering Manager | DevOps & Infrastructure
