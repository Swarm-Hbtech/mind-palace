# Solved Patterns — Example

> This is a starter file with generic examples. Replace with your own patterns.

## Docker container won't start — port already in use
- **Symptoms:** `Error: bind: address already in use` on docker-compose up
- **Context:** Docker Compose, any service with port mapping
- **Failed:** Restarting Docker, changing port in docker-compose.yml
- **Solution:** Find and kill the process using the port: `lsof -i :PORT | grep LISTEN` then `kill -9 PID`. Or use `docker-compose down` first (not just Ctrl+C).
- **Why:** Previous container wasn't properly stopped, ghost process holds the port.
- **Related:** [[Docker compose networking conflict]]
- **Date:** 2026-01-15

## Docker compose networking conflict
- **Symptoms:** Containers can't reach each other by service name, `Connection refused`
- **Context:** Docker Compose with multiple services
- **Failed:** Using localhost, using container IP directly
- **Solution:** Use service name as hostname (e.g., `http://redis:6379`). Ensure both services are in the same network in docker-compose.yml.
- **Why:** Docker Compose creates a default network. Services resolve by name only within the same network.
- **Related:** [[Docker container won't start — port already in use]]
- **Date:** 2026-01-20

## npm install fails with EACCES permission denied
- **Symptoms:** `EACCES: permission denied, mkdir '/usr/local/lib/node_modules'`
- **Context:** Global npm install on Linux/macOS
- **Failed:** Running with sudo (creates more permission issues later)
- **Solution:** Fix npm prefix: `mkdir ~/.npm-global && npm config set prefix '~/.npm-global'` then add `~/.npm-global/bin` to PATH.
- **Why:** Default global prefix requires root. Changing prefix to user directory avoids permission issues permanently.
- **Date:** 2026-02-01

## Git push rejected — diverged branches
- **Symptoms:** `! [rejected] main -> main (non-fast-forward)`
- **Context:** Git push after someone else pushed to the same branch
- **Failed:** `git push --force` (overwrites others' work)
- **Solution:** `git pull --rebase origin main` then `git push`. If conflicts — resolve, `git rebase --continue`, then push.
- **Why:** Local branch is behind remote. Rebase replays your commits on top of the latest remote state.
- **Related:** [[npm install fails with EACCES permission denied]]
- **Date:** 2026-02-10
