<p align="center"><img src="docs/presentation/images/banner-en.png" alt="dgxarley: DGX Spark cluster: Ansible roles that turn four DGX Spark machines into one LLM inference cluster"></p>

# dgxarley: DGX Spark cluster

**English** · [Tiếng Việt](README.vi.md)

An Ansible repository for a K3s cluster with four NVIDIA DGX Spark nodes and one x86 control node. It sets up the QSFP network, installs Kubernetes, and runs one large model across all four machines with SGLang. Open WebUI, document search and monitoring are included. It is a development and experimental project, written for one specific cluster; you will have to adapt it.

**Showcase**: [features, flow, components](docs/presentation/SHOWCASE.md) · **Overview deck**: [PowerPoint](docs/presentation/dgxarley-en.pptx), [PDF](docs/presentation/dgxarley-en.pdf)

<p align="center">
<img src="docs/presentation/images/shot-k9s.png" width="32%" alt="All pods of the cluster in K9s">
<img src="docs/presentation/images/shot-parallel.png" width="32%" alt="Four parallel requests to a 235B model on two Sparks">
<img src="docs/presentation/images/shot-raw.png" width="32%" alt="Raw answer stream with the sglang-raw tool">
</p>

## How it works

<p align="center"><img src="docs/presentation/images/flow-en.png" alt="Base → K3s → Services → Models"></p>

## Cluster layout

| Node | Hardware | Role |
|---|---|---|
| `k3smaster` | HP EliteDesk 800 G4, x86_64 | K3s control plane, web services, UPS monitoring |
| `spark1` | DGX Spark / ASUS Ascent GX10, ARM64 | SGLang head, Ollama for embeddings |
| `spark2` | DGX Spark / ASUS Ascent GX10, ARM64 | SGLang worker, docling-serve |
| `spark3`, `spark4` | DGX Spark / ASUS Ascent GX10, ARM64 | SGLang workers |

The Sparks use two networks: a normal LAN for Kubernetes and a QSFP network with MTU 9000 for NCCL traffic. The VLANs and private addresses in this repository are examples; the real values belong in encrypted vault files.

## Requirements

- SSH access as `root` from the control machine to every node
- Interface names checked on the real hardware (`hw_iface`, `qsfp_interfaces`)
- `openwebui_secret_key` and `openwebui_admin_password` set in Ansible Vault
- The Multus manifest downloaded and patched for K3s, see the [reference](docs/REFERENCE.md#prerequisites)
- Switch ports configured before the playbooks run

## Deploy

```bash
ansible-playbook site.yml        # common, dgx_prepare, k3sserver
ansible-playbook k8s_infra.yml   # after K3s is running
ansible-playbook k8s_dgx.yml     # after K3s is running

ansible-playbook dgx.yml --tags qsfp
ansible-playbook k8s_infra.yml --tags promstack

ansible-playbook site.yml -e 'clevis_luks_passphrase=YOUR_PASSPHRASE'
```

SGLang needs about 7 to 8 minutes to start. Open WebUI is then available on NodePort 30000 of `k3smaster`.

## Models and performance

The model is set with `sglang_model` (default `nvidia/MiniMax-M2.5-NVFP4`) and has its own profile in `sglang_model_profiles`. The project measured these values on its own cluster:

| Measurement | TCP socket | RoCE |
|---|---|---|
| NCCL bus bandwidth | 2.12 GB/s | 9.78 GB/s |
| Qwen3-235B-A22B-NVFP4, 4 parallel requests | 34.6 tok/s | 65.4 tok/s |
| Time to first token, same test | 2.14 s | 0.92 s |

Qwen3.5-397B-A17B-NVFP4 reached 102 tok/s with 8 parallel requests. Your results will differ.

## Test tools

```bash
pip install dgxarley     # Python 3.14 or newer
```

| Command | Use |
|---|---|
| `sglang-test` | Sends parallel requests to SGLang and shows speed |
| `sglang-raw` | Shows the raw answer stream |
| `openwebui-test` | Checks Open WebUI |
| `ollama-test` | Checks Ollama |
| `kceve-kvm`, `kceve-kvm-web` | Work with a KCEVE network KVM |

The package has its own page: [README_pypi.md](README_pypi.md).

## Documentation

- [Reference](docs/REFERENCE.md): network plan, every role and service, SGLang details, switch configuration, screenshots
- [DGX Spark Setup](docs/DGX%20Spark%20Setup%20EN.md): architecture and design
- [QSFP deep dive](docs/DGX%20Spark%20QSFP%20DeepDive%20EN.md): ConnectX-7, MTU, NCCL, Multus
- [SGLang pitfalls](docs/DGX%20Spark%20SGLang%20SM121%20Pitfalls%20EN.md): known problems on this GPU
- [Scaling and outlook](docs/DGX%20Spark%20Setup%20-%20Scaling%20%26%20Outlook%20EN.md) and [Open WebUI details](docs/DGX%20Spark%20Setup%20-%20OpenWebUI%20Details%20EN.md)
- Some guides are also available in German in `docs/`. Notes about bugs in SGLang and other software are the `*_BUG.md` files in the main folder.

## Origin

Roles `common`, `k3sserver`, and `k8s_infra` originate from a sister Ansible repository
and were adapted for this cluster.
`common` and `k3sserver`: no OVS, no knxd, no MQTT, simplified HAProxy/Traefik.
`k8s_infra`: stripped of nfsprovisioner, rookceph, keycloak, mariadb, influxdb, chromadb;
storage changed from NFS/Ceph PVCs to hostPath.

## Authors and acknowledgments

- Repo owner (primary author)
- Additional attributions, inspirations and snippets are noted in code comments

## License
This project is licensed under the LGPL where applicable/possible - see [LICENSE.md](LICENSE.md). Some files/parts may use other licenses: [MIT](LICENSEMIT.md) | [GPL](LICENSEGPL.md) | [LGPL](LICENSELGPL.md). Always check per‑file headers/comments.

## Disclaimer

This is a development/experimental project. For production use, review security settings, customize configurations, and test thoroughly in your environment. Provided "as is" without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages or other liability, whether in an action of contract, tort or otherwise, arising from, out of or in connection with the software or the use or other dealings in the software. Use at your own risk.

## Build status

[![mypy and pytests](https://github.com/hitechcloudvn/dgxarley/actions/workflows/mypynpytests.yml/badge.svg)](https://github.com/hitechcloudvn/dgxarley/actions/workflows/mypynpytests.yml)
[![black-lint](https://github.com/hitechcloudvn/dgxarley/actions/workflows/checkblack.yml/badge.svg)](https://github.com/hitechcloudvn/dgxarley/actions/workflows/checkblack.yml)
![Cumulative Clones](https://img.shields.io/endpoint?logo=github&url=https://gist.githubusercontent.com/hitechcloudvn/3e9b5513788bd4a8af48560724376534/raw/dgxarley_clone_count.json)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/dgxarley?period=total&units=INTERNATIONAL_SYSTEM&left_color=BLACK&right_color=GREEN&left_text=PyPi+Downloads)](https://pepy.tech/projects/dgxarley)
[![PyPI](https://img.shields.io/pypi/v/dgxarley?logo=pypi&logoColor=white)](https://pypi.org/project/dgxarley/)

## Project documents

[License](LICENSE.md) · [Security policy](SECURITY.md) · [Contributing](CONTRIBUTING.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Support](SUPPORT.md)
