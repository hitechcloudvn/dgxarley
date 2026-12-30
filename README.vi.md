<p align="center"><img src="docs/presentation/images/banner-vi.png" alt="dgxarley: cụm DGX Spark: Bộ role Ansible biến bốn máy DGX Spark thành một cụm chạy mô hình ngôn ngữ lớn"></p>

# dgxarley: cụm DGX Spark

[English](README.md) · **Tiếng Việt**

Kho Ansible để dựng cụm K3s gồm bốn máy NVIDIA DGX Spark và một máy điều khiển x86. Bộ này cấu hình mạng QSFP, cài Kubernetes và chạy một mô hình lớn trên cả bốn máy bằng SGLang, kèm Open WebUI, tìm kiếm tài liệu và giám sát. Đây là dự án thử nghiệm, viết cho một cụm cụ thể; bạn cần chỉnh lại cho hệ thống của mình.

**Showcase**: [tính năng, luồng xử lý, thành phần](docs/presentation/SHOWCASE.vi.md) · **Bài giới thiệu**: [PowerPoint](docs/presentation/dgxarley-vi.pptx), [PDF](docs/presentation/dgxarley-vi.pdf)

<p align="center">
<img src="docs/presentation/images/shot-k9s.png" width="32%" alt="Toàn bộ pod của cụm trong K9s">
<img src="docs/presentation/images/shot-parallel.png" width="32%" alt="Bốn yêu cầu song song tới mô hình 235B trên hai máy Spark">
<img src="docs/presentation/images/shot-raw.png" width="32%" alt="Luồng trả lời thô với công cụ sglang-raw">
</p>

## Cách hoạt động

<p align="center"><img src="docs/presentation/images/flow-vi.png" alt="Nền tảng → K3s → Dịch vụ → Mô hình"></p>

## Bố cục cụm

| Node | Hardware | Vai trò |
|---|---|---|
| `k3smaster` | HP EliteDesk 800 G4, x86_64 | Điều khiển K3s, dịch vụ web, giám sát UPS |
| `spark1` | DGX Spark / ASUS Ascent GX10, ARM64 | SGLang head, Ollama cho embedding |
| `spark2` | DGX Spark / ASUS Ascent GX10, ARM64 | SGLang worker, docling-serve |
| `spark3`, `spark4` | DGX Spark / ASUS Ascent GX10, ARM64 | SGLang worker |

Các máy Spark dùng hai mạng: LAN thường cho Kubernetes và mạng QSFP với MTU 9000 cho dữ liệu NCCL. VLAN và địa chỉ nội bộ trong kho chỉ là ví dụ; giá trị thật cần để trong tệp vault đã mã hoá.

## Yêu cầu

- Máy chạy Ansible SSH được bằng `root` vào mọi máy
- Đã kiểm tra tên interface trên phần cứng thật (`hw_iface`, `qsfp_interfaces`)
- Đã đặt `openwebui_secret_key` và `openwebui_admin_password` trong Ansible Vault
- Đã tải và sửa manifest Multus cho K3s, xem [tài liệu tham khảo](docs/REFERENCE.md#prerequisites)
- Đã cấu hình cổng switch trước khi chạy playbook

## Triển khai

```bash
ansible-playbook site.yml        # common, dgx_prepare, k3sserver
ansible-playbook k8s_infra.yml   # khi K3s đã chạy
ansible-playbook k8s_dgx.yml     # khi K3s đã chạy

ansible-playbook dgx.yml --tags qsfp
ansible-playbook k8s_infra.yml --tags promstack

ansible-playbook site.yml -e 'clevis_luks_passphrase=YOUR_PASSPHRASE'
```

SGLang cần khoảng 7 tới 8 phút để khởi động. Sau đó Open WebUI có ở NodePort 30000 của `k3smaster`.

## Mô hình và hiệu năng

Mô hình được đặt bằng `sglang_model` (mặc định `nvidia/MiniMax-M2.5-NVFP4`), mỗi mô hình có hồ sơ riêng trong `sglang_model_profiles`. Dự án đo được các giá trị sau trên cụm của mình:

| Phép đo | TCP socket | RoCE |
|---|---|---|
| Băng thông NCCL | 2,12 GB/s | 9,78 GB/s |
| Qwen3-235B-A22B-NVFP4, 4 yêu cầu song song | 34,6 tok/s | 65,4 tok/s |
| Thời gian tới token đầu, cùng bài đo | 2,14 giây | 0,92 giây |

Qwen3.5-397B-A17B-NVFP4 đạt 102 tok/s với 8 yêu cầu song song. Kết quả của bạn sẽ khác.

## Công cụ kiểm thử

```bash
pip install dgxarley     # Python 3.14 trở lên
```

| Command | Dùng để |
|---|---|
| `sglang-test` | Gửi yêu cầu song song tới SGLang và hiện tốc độ |
| `sglang-raw` | Xem luồng trả lời thô |
| `openwebui-test` | Kiểm tra Open WebUI |
| `ollama-test` | Kiểm tra Ollama |
| `kceve-kvm`, `kceve-kvm-web` | Làm việc với KVM qua mạng KCEVE |

Gói này có trang riêng: [README_pypi.md](README_pypi.md).

## Tài liệu

Các tài liệu chi tiết hiện viết bằng tiếng Anh, một phần có bản tiếng Đức.

- [Tài liệu tham khảo](docs/REFERENCE.md): sơ đồ mạng, từng role và dịch vụ, chi tiết SGLang, cấu hình switch, ảnh chụp
- [DGX Spark Setup](docs/DGX%20Spark%20Setup%20EN.md): kiến trúc và thiết kế
- [QSFP](docs/DGX%20Spark%20QSFP%20DeepDive%20EN.md): ConnectX-7, MTU, NCCL, Multus
- [Các lỗi hay gặp với SGLang](docs/DGX%20Spark%20SGLang%20SM121%20Pitfalls%20EN.md) trên dòng GPU này
- [Mở rộng cụm](docs/DGX%20Spark%20Setup%20-%20Scaling%20%26%20Outlook%20EN.md) và [chi tiết Open WebUI](docs/DGX%20Spark%20Setup%20-%20OpenWebUI%20Details%20EN.md)
- Ghi chú về lỗi của SGLang và phần mềm khác nằm ở các tệp `*_BUG.md` trong thư mục gốc.

## Nguồn gốc

Các role `common`, `k3sserver` và `k8s_infra` lấy từ một kho Ansible khác và được chỉnh lại cho cụm này. `common` và `k3sserver` bỏ OVS, knxd, MQTT và đơn giản hoá HAProxy, Traefik. `k8s_infra` bỏ nfsprovisioner, rookceph, keycloak, mariadb, influxdb, chromadb và chuyển lưu trữ từ PVC NFS/Ceph sang hostPath.

## Tác giả và ghi nhận

- Chủ kho (tác giả chính)
- Các nguồn tham khảo và đoạn mã mượn được ghi trong chú thích mã nguồn

## Giấy phép

Dự án dùng LGPL ở những phần có thể áp dụng, xem [LICENSE.md](LICENSE.md). Một số tệp dùng giấy phép khác: [MIT](LICENSEMIT.md), [GPL](LICENSEGPL.md), [LGPL](LICENSELGPL.md). Hãy luôn xem phần đầu và chú thích của từng tệp.

## Miễn trừ trách nhiệm

Đây là dự án phát triển và thử nghiệm. Trước khi dùng thật, hãy xem lại thiết lập bảo mật, chỉnh cấu hình và kiểm thử kỹ trong môi trường của bạn. Phần mềm được cung cấp nguyên trạng, không có bất kỳ bảo đảm nào, và tác giả không chịu trách nhiệm về thiệt hại phát sinh khi sử dụng. Bản tiếng Anh trong [README.md](README.md#disclaimer) là bản đầy đủ.

## Trạng thái build

[![mypy and pytests](https://github.com/hitechcloudvn/dgxarley/actions/workflows/mypynpytests.yml/badge.svg)](https://github.com/hitechcloudvn/dgxarley/actions/workflows/mypynpytests.yml)
[![black-lint](https://github.com/hitechcloudvn/dgxarley/actions/workflows/checkblack.yml/badge.svg)](https://github.com/hitechcloudvn/dgxarley/actions/workflows/checkblack.yml)
![Cumulative Clones](https://img.shields.io/endpoint?logo=github&url=https://gist.githubusercontent.com/hitechcloudvn/3e9b5513788bd4a8af48560724376534/raw/dgxarley_clone_count.json)
[![PyPI Downloads](https://static.pepy.tech/personalized-badge/dgxarley?period=total&units=INTERNATIONAL_SYSTEM&left_color=BLACK&right_color=GREEN&left_text=PyPi+Downloads)](https://pepy.tech/projects/dgxarley)
[![PyPI](https://img.shields.io/pypi/v/dgxarley?logo=pypi&logoColor=white)](https://pypi.org/project/dgxarley/)

## Tài liệu dự án

[Giấy phép](LICENSE.md) · [Chính sách bảo mật](SECURITY.md) · [Đóng góp](CONTRIBUTING.md) · [Quy tắc ứng xử](CODE_OF_CONDUCT.md) · [Hỗ trợ](SUPPORT.md)
