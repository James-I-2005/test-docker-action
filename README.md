# Docker Action Test Repository

This is a test repository to verify Docker push workflow.

## Setup Instructions

1. Create a new repository on GitHub
2. Push these files to the repository
3. Set up GitHub Secrets:
   - `DOCKER_USERNAME`: Your Docker Hub username
   - `DOCKERHUB_TOKEN`: Your Docker Hub access token
4. Create a PR to main branch to trigger the workflow

## Files

- `.github/workflows/docker-push.yml`: GitHub Action workflow
- `Dockerfile`: Simple Python Docker image
- `requirements.txt`: Test dependencies