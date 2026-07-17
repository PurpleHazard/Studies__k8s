

### Section 5
## Topic: Updates & Rollbacks

- Update: *Load a new version of a software out on the pods.*
    - How: Change the image version under `spec>containers>image`.
- Rollback: *Reapply the old version from before.*
    - How:
        - 1: `kubectl rollout undo deployment/<path_to_deployment.yaml> -n <namespace>`
        - 2: Add a strategy to for __rollingUpdates__ in the deployment file.