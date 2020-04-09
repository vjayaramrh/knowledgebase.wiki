1. To add verbosity when creating a cluster or loading image, use the `-v 256` option such as below
```
kind load -v 256 docker-image ovn-daemonset-f:dev --name ${CLUSTER_NAME}
```