# Manage multiple K8s clusters

> Add configuration in ~/.kube/config with your k8s clusters
```
apiVersion: v1
current-context: cluster-1
kind: Config
preferences: {}
clusters:

- cluster:
    certificate-authority-data: fake-ca-file
    server: https://<ip>:6443
  name: cluster-1
- cluster:
    certificate-authority-data: fake-ca-file
    server: https://<ip>:6443
  name: cluster-2
contexts:

- context:
    cluster: cluster-1
    user: admin-cluster-1
  name: cluster-1
- context:
    cluster: cluster-2
    user: admin-cluster-2
  name: cluster-2
users:

- name: cluster-1
  user:
    client-certificate-data: fake-cert-file
    client-key-data: fake-key-file
- name: cluster-2
  user:
    client-certificate-data: fake-cert-file
    client-key-data: fake-key-file
```

> Switch context by `kubectl config use-context cluster-2`