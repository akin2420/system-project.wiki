# Week 2 Progress Note

## Done
- `start.sh` fully implemented (idempotent):
  - creates the `sis-net` bridge network and the `sis-pgdata` named volume
  - starts the official `postgres:latest` container (handles running / stopped / missing states)
  - waits for database readiness with `pg_isready` (retry limit from `DB_WAIT_RETRIES`)
  - builds `akin2420a/sis-project-app` and runs the app container on the same network with DB settings as environment variables
- `stop.sh`: removes app and db containers, then the network; keeps the volume
- `status.sh`: shows containers, network, volume, database readiness and image status
- `push.sh`: pushes the image to Docker Hub with a version tag and `latest`
- First image published: https://hub.docker.com/r/akin2420a/sis-project-app (`v0.2`, `latest`)
- README updated with Docker Hub link, architecture and scripts table
- All scripts pass `shellcheck`

## Decisions
- Containers are removed before the network in `stop.sh`, because Docker cannot remove a network with attached containers
- The volume is mounted at `/var/lib/postgresql` (layout used by recent official postgres images)
- Docker Hub login uses a personal access token, never stored in the repository

## Problems and solutions
- VM clock was one week behind, so commits would get wrong dates -> enabled NTP with `timedatectl`
- `permission denied` on the Docker socket -> user added to the `docker` group, VM rebooted
- `status.sh` printed "not created" on a new line -> check that the container exists before reading its state

## Next week (Week 3)
- Connect to PostgreSQL with libpqxx
- Implement add / list / update / delete with transactions
- Input validation, error handling and logging
- Unit and integration tests (8-10), GitHub Actions CI
- `reset.sh`, MANUAL.md, INSTALL.md, release `v1.0`