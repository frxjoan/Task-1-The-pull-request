# Task-1-The-pull-request

## Before running the environment check
Run this command to check that Docker is running:

```bash
docker info
```

If Docker reports that it cannot connect to the Docker daemon, start Docker Desktop and run `docker info` again before running the setup script.
If you use WSL with Docker Desktop, start Docker Desktop on Windows before running the setup script.

## Environment verification

Run the following command from the directory containing the setup script:

```bash
bash check-setup.sh
```

All environment checks should return `[ OK ]`.
