# eks-workshop-reinvent

## Dev container

Open the repository in a dev container to use `ghcr.io/maazghani/eks-workshop-reinvent:latest`. The Debian 12 image includes AWS CLI v2, kubectl, eksctl, and Helm for amd64 and arm64. The dev container checks the tools after creation.

If a local pull requires authentication, run `docker login ghcr.io` with your GitHub username and a classic personal access token with `read:packages` access.

Export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, and `AWS_REGION` on your host before opening the container, or run `aws configure` inside the container. Use `sudo apt-get install` for extra tools.

The **Publish devcontainer image** workflow updates `:latest` when dev container files change on `main`. You can also run the workflow manually on `main`.
