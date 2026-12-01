# Week 1 Progress Note

## Done
- Created GitHub repository with `main` and `develop` branches (school email)
- Protected `main` and `develop` (PR required, no force push)
- Created Docker Hub account (school email): `akin2420a`
- Set up development environment: Ubuntu 26.04, g++, CMake, Docker, shellcheck, libpqxx
- Created milestones (Week 1/2/3), labels, issues and a GitHub Projects board
- Added README.md, LICENSE, .gitignore, .env.example
- Added `scripts/start.sh` and `scripts/stop.sh` skeletons (set -euo pipefail, trap, .env loading)
- Added C++ skeleton (CMake, C++17) and an initial Dockerfile; image builds and runs
- Added PR template with self-review checklist and issue template

## Decisions
- Build system: CMake with C++17
- Branch strategy: `main` / `develop` / `feature/*`, all changes via Pull Request
- Bash scripts use strict mode and are checked with shellcheck
- `.env` is never committed; `.env.example` is the template

## Problems and solutions
- Heredoc (`cat <<EOF`) did not terminate in the terminal -> used `nano` instead

## Next week (Week 2)
- Implement network, volume and PostgreSQL container in `start.sh`
- Wait for database readiness with `pg_isready`
- Implement `stop.sh` and `status.sh`
- Push the first application image to Docker Hub