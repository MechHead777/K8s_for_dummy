# k8s-for-dummy

Exactly what it sounds like: my Kubernetes practice repo from when I was still getting comfortable with the fundamentals. Not polished, not meant to be. This is where I broke things on purpose to understand why.

## What I actually practiced here

- **Deployment strategies**: `deploy.yaml` runs a rolling update (`maxUnavailable: 1`, `maxSurge: 1`), `deploy-recreate.yaml` runs the same deployment with `Recreate` instead, so I could watch the difference in pod churn and downtime firsthand instead of just reading about it
- **Namespaces**: working out how to isolate workloads properly instead of dumping everything into `default`
- **Deploying a real app**: got Mealie (a self-hosted recipe manager) running end to end, not just a throwaway nginx pod
- **k9s**: picked this up partway through once `kubectl get pods` in five different terminals got old

## Why it's messy

Because it's a practice repo, not a project. The commit history and a couple of file names reflect that honestly. I'd rather show real learning in progress than a repo that looks like it was written for an audience from the first commit.
