# Docker Compose Examples

A collection of Docker Compose configurations demonstrating multi-service architectures.

## Projects

### [nginx-lb](nginx-lb/)

An Nginx load balancer distributing traffic across two Flask web applications with a shared Redis instance for hit counting.

**Services:**

| Service | Description | Port |
|---------|-------------|------|
| `lb` | Nginx reverse proxy (least_conn) | `80` |
| `app1` | Flask app with Redis hit counter | `5000` |
| `app2` | Flask app with Redis hit counter | `5001` |
| `redis` | Redis (Alpine) | internal |
| `percona` | Percona Server for MySQL 8.0 | `6603` |

**Quick start:**

```bash
cd nginx-lb
docker compose up --build
```

Then open http://localhost.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Docker Compose](https://docs.docker.com/compose/install/)

## License

[Apache License 2.0](LICENSE)
