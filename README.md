# Pandia TrueNAS Apps Catalog

Custom TrueNAS app catalog forked from [truenas/apps](https://github.com/truenas/apps).

This repository contains Docker Compose-based app definitions for use with TrueNAS SCALE 25.x (Electric Eel+).

## Apps

### Stable Train (iX-maintained examples)

| App | Description |
|-----|-------------|
| **plex** | Media server for streaming movies, TV, and music |
| **nextcloud** | Self-hosted productivity platform (with PostgreSQL) |
| **minio** | S3-compatible object storage |
| **ix-app** | Generic custom container template |

### Community Train

| App | Description |
|-----|-------------|
| **jellyfin** | Free media server |
| **audiobookshelf** | Self-hosted audiobook and podcast server |
| **metube** | YouTube video downloader |

## Adding Custom Apps

Follow the patterns in the example apps above. Each app needs:

```
ix-dev/{train}/{app-name}/
├── app.yaml              # App metadata (version, categories, capabilities)
├── ix_values.yaml        # Default values (images, ports, container names)
├── questions.yaml        # UI form schema (groups → questions → variables)
├── item.yaml             # Version tracking
├── README.md             # Short description
├── app_migrations.yaml   # Migration rules (if upgrading from older versions)
├── migrations/           # Migration scripts
└── templates/
    ├── docker-compose.yaml          # Jinja2 template using library functions
    └── test_values/
        └── basic-values.yaml        # CI test configuration
```

The `library/` directory contains shared Python modules for rendering
Docker Compose configurations (storage, networking, healthchecks, database deps, etc.).

## Upstream Sync

This is a fork of `truenas/apps`. To pull upstream changes:

```bash
git remote add upstream https://github.com/truenas/apps.git
git fetch upstream master
git merge upstream/master  # resolve conflicts as needed
```

## Original Documentation

See [CONTRIBUTIONS.md](CONTRIBUTIONS.md) for the full contributor guide from the upstream project.

## License

See [LICENSE](LICENSE) for details.
