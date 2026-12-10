# Eclipse SLM capability: K3s cluster

This repository is a deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm). It sets up a
highly available [K3s](https://k3s.io) Kubernetes cluster (embedded etcd) on several hosts, scales its agents up and
down and deploys / undeploys services on it from Kubernetes manifest files.

### Cluster member types

| Member type (inventory group) | Name in the SLM | Minimum number | Scalable |
|---|---|---|---|
| `k3s_server` | Server | 3 | no |
| `k3s_agent` | Agent | 1 | yes |

The first host of `k3s_server` is the first server: it initialises the cluster, the other servers and the agents join
it with its node token and its default IPv4 address.

### Actions

- **INSTALL** (`install.yml`, role `setup`): on all hosts, downloads the official installer from `https://get.k3s.io`;
  on a Raspberry Pi (device-tree model, `/etc/rpi-issue` or `lsb_release` id `Raspbian`) whose memory cgroup
  controller is disabled, adds `cgroup_memory=1 cgroup_enable=memory` to `/boot/firmware/cmdline.txt` (Raspberry Pi
  OS 12+ and Ubuntu; `/boot/cmdline.txt` on older Raspberry Pi OS) and reboots the host, only if the parameters were
  added; on CentOS, stops `firewalld`.
  - first server: installs pip and the Python package `kubernetes` (needed by DEPLOY / UNDEPLOY) and installs K3s with
    `server --cluster-init` in version `k3s_version` (default `v1.37.3+k3s1`; `k3s_version_cgroup_v1`, default
    `v1.34.13+k3s1`, on a host with cgroup v1, because Kubernetes 1.35+ no longer runs on cgroup v1),
  - other servers: join as `server` with the version the first server runs (`k3s --version`); a server with cgroup v1
    in a cluster newer than `k3s_version_cgroup_v1` fails,
  - agents: join as agent with the version the first server runs; on a host with cgroup v1 with
    `k3s_version_cgroup_v1` if the cluster is newer (at most three minor versions older than the cluster, otherwise
    the job fails).

  All nodes thus run the version of the first server, also when SCALE_UP adds an agent to a cluster that was installed
  with an older default. Hosts that already run K3s are skipped.
  Result: the kubeconfig of the cluster, with the address (`ansible_host`) of the first server instead of `127.0.0.1`,
  as secret output `kube_conf` (`set_stats` key `slm_secret_outputs.kube_conf`); the SLM stores it in Vault
  (`resources/<clusterId>`).
- **UNINSTALL** (`uninstall.yml`): runs the K3s uninstall scripts (`k3s-agent-uninstall.sh`, `k3s-uninstall.sh`) on
  all servers and agents.
- **SCALE_UP** (`scaleup.yml`): installs K3s as agent (in the version of the first server, see INSTALL) on the hosts in
  `scale_target` and joins them to the cluster.
- **SCALE_DOWN** (`scaledown.yml`): uninstalls K3s on the hosts in `scale_target`, then cordons and deletes their nodes
  via `kubectl` on the first server.
- **DEPLOY** (`deploy.yml`, role `use`, on the first server): creates the namespace `service_id` and applies
  `manifest_file` in it.
- **UNDEPLOY** (`undeploy.yml`, on the first server): deletes the namespace `service_id`.

`scale_target` is the inventory group of the host that is added or removed by a scale job; the other cluster members
are only in the groups of their member type. Scaling only applies to agents.

Supported targets: hosts with Python 3.9 or newer (ansible-core 2.22), tested on Jenkins with Ubuntu 22.04 (see
[Tests](#tests)); Raspberry Pi OS is supported but not tested automatically. Ubuntu 18.04 / 20.04 and CentOS 7 / 8 ship
an older Python: they are no longer tested and only work with a newer Python installed first (see [Execution
environment](#execution-environment)); their molecule scenarios are kept but not run. The capability supports the
deployment type `KUBERNETES`; all hosts use the connection type `ssh`.

### Parameters

| Action | Variable | Description |
|---|---|---|
| INSTALL, SCALE_UP | `k3s_exec` (optional) | Additional arguments for `k3s server` / `k3s agent` |
| INSTALL | `k3s_version` (optional) | K3s version of the cluster (installed on the first server, the other nodes follow it), default `v1.37.3+k3s1` |
| INSTALL, SCALE_UP | `k3s_version_cgroup_v1` (optional) | K3s version for hosts with cgroup v1, default `v1.34.13+k3s1` |
| DEPLOY | `service_id` | Id of the service instance; used as namespace |
| DEPLOY | `manifest_file` | Content of the Kubernetes manifest file (one or more YAML documents) |
| UNDEPLOY | `service_id` | Id of the service instance whose namespace is deleted |

## Usage with Eclipse SLM

1. Import the capability in the SLM by repository URL and tag (*Resource Management → Capabilities → Import*), e.g.
   `https://github.com/eclipse-slm/slm-dc-k3s` and tag `1.1.0`. The SLM fills `repo` and `ref` of every action from
   this URL and tag and replaces `${capability.version}` in the image with the tag.
2. Create a cluster in the *Clusters* view of the SLM UI: choose the capability K3s and assign at least 3
   resources as Server and 1 as Agent. Agents can be added and removed later (scale up / down).
3. Deploy service offerings of deployment type `KUBERNETES` on the cluster.

The playbooks follow the contract of the SLM `ansible_service` (playbook contract `1.0`, see
`docs/development/playbook-migration.md` in the SLM repository). A job targets a plain list of resources
(`slm.resource_ids`); every cluster member is in the inventory group `ssh` and in the group of its member type. The
playbooks never target `all` (which includes `localhost`) and install nothing at job start.

## Usage without Eclipse SLM

The playbooks can be run with plain `ansible-playbook`; they read no `slm` / `slm_secrets` variables. Inventory
(`inventory.ini`), hosts reachable as a user with `sudo`:

```ini
[k3s_server]
server-1 ansible_host=192.168.1.11
server-2 ansible_host=192.168.1.12
server-3 ansible_host=192.168.1.13

[k3s_agent]
agent-1 ansible_host=192.168.1.21

# only for scaleup.yml / scaledown.yml: the agent to add or remove
# (for scaledown.yml it is also listed in k3s_agent)
[scale_target]
agent-2 ansible_host=192.168.1.22

[ssh:children]
k3s_server
k3s_agent
scale_target

[all:vars]
ansible_user=ubuntu
```

Extra vars for DEPLOY / UNDEPLOY (`vars.yml`; the other actions need none):

```yaml
service_id: my-service
manifest_file: |
  apiVersion: v1
  kind: ConfigMap
  metadata:
    name: example
  data:
    key: value
```

Dependencies, either

- installed locally: `ansible-galaxy collection install -r collections/requirements.yml` (the playbooks need no
  roles, `roles/requirements.yml` is empty), then

  ```bash
  ansible-playbook -i inventory.ini install.yml
  ansible-playbook -i inventory.ini deploy.yml -e @vars.yml
  ```

- or by running inside the execution environment image of the capability (working directory `/runner`, user
  `1000:0`, home `/home/runner`; the SSH keys must be readable by uid 1000):

  ```bash
  docker run --rm -v "$PWD:/runner/project" -v ~/.ssh:/home/runner/.ssh:ro \
    ghcr.io/eclipse-slm/ansible-ee-k3s:1.1.0 \
    ansible-playbook -i /runner/project/inventory.ini /runner/project/install.yml
  ```

The kubeconfig is returned by `install.yml` only as `set_stats` data, which plain `ansible-playbook` does not print.
Standalone, read it from the first server: `/etc/rancher/k3s/k3s.yaml` (readable by root), and replace the server
address `https://127.0.0.1:6443` by the address of the first server.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-k3s`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM)
  and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-k3s:X.Y.Z`, the branch `main`
builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-k3s:${capability.version}`; the SLM replaces the placeholder with the imported tag, so
playbooks and image always have the same version.

ansible-core 2.22 requires **Python 3.9 or newer on the target hosts**. Hosts whose system Python is older (Ubuntu
20.04 and 18.04, CentOS 8 and 7) need a newer Python (e.g. built by the role `slm-ansible-role-python`) and
`ansible_python_interpreter` pointing to it. Capability versions up to 1.1.x run on the base image
`ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (ansible-core 2.17, Python 3.7 or newer on the targets).

## Tests

The playbooks are tested with molecule **in the execution environment of the capability**, i.e. with exactly the
ansible-core, collections, roles and Python packages the SLM runs them with
([eclipse-slm/slm#97](https://github.com/eclipse-slm/slm/issues/97)). The test image
`ghcr.io/eclipse-slm/ansible-ee-k3s:<tag>-molecule` is the execution environment plus molecule and the molecule drivers
(OpenStack, vSphere, docker), built by `.github/workflows/build-execution-environment.yml` next to the execution
environment (tag `X.Y.Z` -> `:X.Y.Z-molecule`, `main` -> `:main-molecule`, pull requests build only).

**VM tests on Jenkins** (`Jenkinsfile`, vSphere): one parallel branch per platform runs in the test image (as root) and

1. installs the test-only create/destroy role `molecule_vsphere`
   ([eclipse-slm/molecule_vsphere](https://github.com/eclipse-slm/molecule_vsphere)) from the root `requirements.yml`
   (nothing of the execution environment is installed at test time),
2. creates the VMs (5 VMs per platform: 3 servers, 2 agents; one of them is the host added / removed by scale up /
   down) and runs install, scale up, scale down (role `setup`), deploy, undeploy (role `use`), uninstall as molecule
   scenarios `<step>-<platform>`,
3. destroys the VMs.

Image: `ghcr.io/eclipse-slm/ansible-ee-k3s:<tag>-molecule` for a tag build, `:main-molecule` for all other builds; the
job parameter / environment variable `MOLECULE_TEST_IMAGE` overrides it. Branch builds therefore use the execution
environment of `main`: a change of `execution-environment/` is tested on Jenkins only after its merge (the pull request
build of the image in GitHub Actions covers the image itself). Credentials: `VSPHERE_USER`, `VSPHERE_PASSWORD` (Jenkins
credential `jenkins_infra_account`) and `VSPHERE_HOSTNAME` (Jenkins environment), read by `molecule_vsphere`. Jenkins
does not report its results to GitHub.

There are **no container tests** in GitHub Actions for this capability: a multi-node k3s cluster needs several hosts
with their own kernels (cgroups, kernel modules, iptables of the cluster network). Approach and limits:
`ee/README.md` (section *Molecule tests*) in [eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | Jenkins (vSphere VMs) | GitHub Actions (containers) |
|---|---|---|
| Ubuntu 22.04 | ✓ template `ubuntu-22-04` | – |
| Raspbian | – (scenarios exist, not in the `Jenkinsfile`) | – |
| Ubuntu 18.04 / 20.04 / 21.10, CentOS 7 / 8 | – (no longer tested: Python < 3.9; scenarios kept, not run) | – |

There are no scenarios (vSphere templates) for newer distributions such as Ubuntu 24.04 yet.

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | 1.0.0 | – | AWX based execution |
| 1.4.0 | – | – | not part of the default import |
| 1.5.0 | 1.1.0 | 1.0 | `ansible_service`; development import |
| 1.5.0 | 2.0.0 | 1.0 | `ansible_service`; ansible-core 2.22 (targets need Python >= 3.9) |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): a capability
is compatible if its contract has the same major version as the one of the SLM and a minor version less than or equal
to it; the SLM rejects incompatible capabilities at import.

## License

MIT License, see [LICENSE](LICENSE).
