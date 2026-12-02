# eks-workshop-reinvent
## Dev container

`.devcontainer/` provides a Debian 12 environment with AWS CLI v2, kubectl, eksctl and Helm.
Export `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN` and `AWS_REGION`
on your host before opening the container (or run `aws configure` inside). `sudo apt-get install` works for extra tools.
