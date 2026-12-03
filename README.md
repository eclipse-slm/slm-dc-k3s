# Ansible Collection - fabos.k3s

Documentation for the collection.

The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository). A job targets a plain list of resources (`slm.resource_ids`); every cluster member is in the inventory
group `ssh` and in the group of its cluster member type (`k3s_server`, `k3s_agent`). The first host of `k3s_server` is
the first server. In scale up / scale down jobs the host to add or remove is additionally in the group `scale_target`.
`install.yml` returns the kubeconfig of the new cluster as secret output `kube_conf` (`slm_secret_outputs`). Nothing is
installed at job start: the collections of `collections/requirements.yml` are baked into the image
`ghcr.io/eclipse-slm/ansible-ee-k3s`.
