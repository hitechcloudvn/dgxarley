<p align="center"><img src="images/banner-en.png" alt="dgxarley: DGX Spark cluster"></p>

# dgxarley: DGX Spark cluster: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

Ansible roles that turn four DGX Spark machines into one LLM inference cluster.

Download: [PowerPoint](dgxarley-en.pptx) · [PDF](dgxarley-en.pdf)

## What it solves

| Before | With this project |
| --- | --- |
| A large model does not fit in the memory of one Spark | SGLang splits it over up to four nodes |
| Nodes talk over TCP and the GPU waits | RoCE on the QSFP ports, 9.78 GB/s measured instead of 2.12 |
| Dozens of manual steps on five machines | Playbooks you can run again, with tags for each part |

## What gets installed

<img src="images/features-en.png" alt="Distributed inference; QSFP fabric; Open WebUI; Monitoring; Disk unlock; Test tools">

## Screenshots

**All pods of the cluster in K9s**

<img src="../../docs/presentation/images/shot-k9s.png" alt="All pods of the cluster in K9s">

**Four parallel requests to a 235B model on two Sparks**

<img src="../../docs/presentation/images/shot-parallel.png" alt="Four parallel requests to a 235B model on two Sparks">

**Raw answer stream with the sglang-raw tool**

<img src="../../docs/presentation/images/shot-raw.png" alt="Raw answer stream with the sglang-raw tool">

## From bare machines to a chat window

<img src="images/flow-en.png" alt="Base → K3s → Services → Models">

## Main parts

| Part | What it does |
| --- | --- |
| roles/common, dgx_prepare | System, SSH, firewall, QSFP network, kernel settings |
| roles/k3sserver | K3s, HAProxy, Traefik, CoreDNS |
| roles/k8s_dgx | SGLang, vLLM, Ollama, Open WebUI, SearXNG, docling |
| roles/k8s_infra | Certificates, secrets, databases, monitoring |
| roles/clevis, nut, mikrotik.yml | Disk unlock, UPS and switch |
| dgxarley/ | Python test and benchmark tools |
| docs/ and *_BUG.md | Design guides and notes on upstream bugs |

## Before the first playbook

1. Give Ansible SSH access as root on every node
2. Set the real interface names in host_vars
3. Put passwords in Ansible Vault
4. Run site.yml, then k8s_infra.yml and k8s_dgx.yml

```bash
# hosts.yml, group_vars and host_vars first

ansible-playbook site.yml        # base system, network, K3s
ansible-playbook k8s_infra.yml   # monitoring, databases, TLS
ansible-playbook k8s_dgx.yml     # SGLang, Open WebUI, Ollama

# test tools from PyPI
pip install dgxarley
sglang-test --help
```

## Read before you copy it

- **Experimental.** Review the security settings and test before any production use
- **One cluster, one network.** VLANs and addresses are examples; switches and interface names must match yours
- **Numbers are for this setup.** The benchmark results come from the README and depend on model and hardware
- **Python 3.14.** The dgxarley package needs Python 3.14 or newer

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](dgxarley-en.pdf)
