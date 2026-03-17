# AGENTS.md

## Cursor Cloud specific instructions

### Project Overview

OpenIM Server is a Go-based open-source instant messaging server platform (microservices architecture). See `README.md` for full details.

### Prerequisites

- **Go 1.22.7** (specified in `go.mod`)
- **Docker** + Docker Compose (for infrastructure: MongoDB, Redis, Kafka, etcd, MinIO)
- **Mage** build tool (installed via `bootstrap.sh` or `go install github.com/magefile/mage@latest`)
- **golangci-lint** for linting

### Infrastructure Services

Start infrastructure via Docker Compose from the repo root:

```
docker compose up -d mongodb redis etcd kafka minio
```

Default ports and credentials are in `.env` and `config/*.yml` (e.g. MongoDB:37017, Redis:16379, Kafka:19094, etcd:12379, MinIO:10005).

### Build & Run

- `mage build` — compiles all service and tool binaries to `_output/bin/`
- `mage start` — runs component checks, then starts all services (reads `start-config.yml` for which binaries to launch)
- `mage check` — verifies all services are running and listening on expected ports
- `mage stop` — stops all running services

Mage must be on `$PATH`. If installed to `~/.local/bin`, ensure that directory is in `$PATH`:
```
export PATH="$HOME/.local/bin:$HOME/go/bin:$PATH"
```

### API

The `openim-api` service listens on port **10002**. Key endpoints:

- `POST /auth/get_admin_token` — get admin JWT (no auth required; body: `{"secret":"openIM123","userID":"imAdmin"}`)
- `POST /user/user_register` — register users (requires admin token in `token` header)
- `POST /msg/send_msg` — send a message between users

All POST endpoints require `operationID` header and `token` header (except whitelisted endpoints like `/auth/get_admin_token`).

### Testing

- Unit tests: `go test -timeout 30s ./pkg/localcache/... ./pkg/tools/... ./pkg/common/convert/... ./internal/msggateway/...`
- Some test packages (e.g. `pkg/common/config`) have fixture-dependent tests that may fail in different environments — this is expected.
- Some tests may hang if they attempt to connect to infrastructure services that aren't running; use `-timeout` flag.
- E2E tests are under `test/e2e/` but require a fully running server.

### Linting

The `.golangci.yml` config references `fieldalignment` linter which was removed from golangci-lint. To run lint, either:
- Use `--no-config` with explicit linter list, or
- Remove `fieldalignment` from the `enable` list in `.golangci.yml` before running

Example working command:
```
golangci-lint run --no-config --disable-all \
  --enable=typecheck,gofmt,govet,gosimple,errcheck,ineffassign,revive,unconvert,dupl,dupword,errname,goconst,gosec,misspell,staticcheck,unused,godot,bodyclose,stylecheck \
  --timeout=5m ./...
```

### Gotchas

- Docker must be started manually in Cloud Agent environments (nested Docker-in-Docker requires fuse-overlayfs and iptables-legacy).
- The `bootstrap.sh` script tries to install Mage to `/usr/local/bin` which may need `sudo`. Install to `~/.local/bin` instead using `GOBIN=~/.local/bin go install github.com/magefile/mage@latest`.
- After `mage start`, wait a few seconds for all services to register with etcd before making API calls.
- The `config/minio.yml` has `externalAddress: http://external_ip:10005` — for local dev, file uploads via external URL won't work unless this is updated to `http://localhost:10005`.

### Go2 Robot Dog Simulation (go2_simulation/)

A Docker-based simulation environment for the Unitree Go2 robot dog is available under `go2_simulation/`.

**Version stack:** Ubuntu 22.04 + ROS2 Humble + Gazebo Classic 11 + Nav2 + CHAMP quadruped controller

**Quick start:**
```bash
cd go2_simulation
docker compose build     # ~6 min first build
docker compose up -d     # start container
# Launch Gazebo headless:
docker exec -d go2_simulation bash -c "source /opt/ros/humble/setup.bash && source /ros2_ws/install/setup.bash && export GAZEBO_MODEL_PATH=/ros2_ws/src/go2_nav2_ros2/aws-robomaker-small-warehouse-world/models:\$GAZEBO_MODEL_PATH && ros2 launch champ_config gazebo.launch.py use_sim_time:=true gui:=false"
# Launch Nav2 (after Gazebo is up):
docker exec -d go2_simulation bash -c "source /opt/ros/humble/setup.bash && source /ros2_ws/install/setup.bash && ros2 launch champ_config navigate.launch.py sim:=true rviz:=false"
# Send navigation goal:
docker exec go2_simulation bash -c "source /opt/ros/humble/setup.bash && source /ros2_ws/install/setup.bash && ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose '{pose: {header: {frame_id: \"map\"}, pose: {position: {x: 2.0, y: 1.0}, orientation: {w: 1.0}}}}'"
```

**Key ROS2 topics:** `/cmd_vel` (velocity), `/scan` (lidar), `/odom` (odometry), `/tf`, `/imu/data`, `/joint_states`

**Sim-to-real:** The Nav2 config and launch files transfer directly to a real Go2 by replacing Gazebo with `unitree_ros2` CycloneDDS bridge. See `go2_simulation/README.md` for details.
