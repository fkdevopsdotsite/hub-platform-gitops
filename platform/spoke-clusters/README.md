# spoke-clusters

One `XK3sCluster` manifest per Spoke cluster, added by the Backstage template `k3s-cluster`
(pull request reviewed by platform-admins). ArgoCD syncs this directory recursively – no kustomization
needed. Deleting a file deprovisions the VMs.
