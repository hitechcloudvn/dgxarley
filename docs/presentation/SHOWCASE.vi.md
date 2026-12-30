<p align="center"><img src="images/banner-vi.png" alt="dgxarley: cụm DGX Spark"></p>

# Showcase: dgxarley: cụm DGX Spark

[English](SHOWCASE.md) · **Tiếng Việt** · [Về README](../../README.vi.md)

Bộ role Ansible biến bốn máy DGX Spark thành một cụm chạy mô hình ngôn ngữ lớn.

Tải về: [PowerPoint](dgxarley-vi.pptx) · [PDF](dgxarley-vi.pdf)

## Giải quyết vấn đề gì

| Trước đây | Với dự án này |
| --- | --- |
| Mô hình lớn không vừa bộ nhớ của một máy Spark | SGLang chia mô hình cho tối đa bốn máy |
| Các máy nói chuyện qua TCP, GPU phải chờ | RoCE trên cổng QSFP, đo được 9,78 GB/s thay vì 2,12 |
| Hàng chục bước làm tay trên năm máy | Playbook chạy lại được, có tag cho từng phần |

## Những gì được cài

<img src="images/features-vi.png" alt="Suy luận phân tán; Mạng QSFP; Open WebUI; Giám sát; Mở khoá ổ đĩa; Công cụ kiểm thử">

## Hình ảnh thực tế

**Toàn bộ pod của cụm trong K9s**

<img src="../../docs/presentation/images/shot-k9s.png" alt="Toàn bộ pod của cụm trong K9s">

**Bốn yêu cầu song song tới mô hình 235B trên hai máy Spark**

<img src="../../docs/presentation/images/shot-parallel.png" alt="Bốn yêu cầu song song tới mô hình 235B trên hai máy Spark">

**Luồng trả lời thô với công cụ sglang-raw**

<img src="../../docs/presentation/images/shot-raw.png" alt="Luồng trả lời thô với công cụ sglang-raw">

## Từ máy trống tới cửa sổ chat

<img src="images/flow-vi.png" alt="Nền tảng → K3s → Dịch vụ → Mô hình">

## Các phần chính

| Thành phần | Nhiệm vụ |
| --- | --- |
| roles/common, dgx_prepare | Hệ thống, SSH, tường lửa, mạng QSFP, tham số kernel |
| roles/k3sserver | K3s, HAProxy, Traefik, CoreDNS |
| roles/k8s_dgx | SGLang, vLLM, Ollama, Open WebUI, SearXNG, docling |
| roles/k8s_infra | Chứng chỉ, bí mật, cơ sở dữ liệu, giám sát |
| roles/clevis, nut, mikrotik.yml | Mở khoá ổ, UPS và switch |
| dgxarley/ | Công cụ kiểm thử và đo bằng Python |
| docs/ và *_BUG.md | Tài liệu thiết kế và ghi chú lỗi của phần mềm gốc |

## Trước playbook đầu tiên

1. Cho Ansible quyền SSH root vào mọi máy
2. Khai báo đúng tên interface trong host_vars
3. Đặt mật khẩu trong Ansible Vault
4. Chạy site.yml, rồi k8s_infra.yml và k8s_dgx.yml

```bash
# hosts.yml, group_vars and host_vars first

ansible-playbook site.yml        # base system, network, K3s
ansible-playbook k8s_infra.yml   # monitoring, databases, TLS
ansible-playbook k8s_dgx.yml     # SGLang, Open WebUI, Ollama

# test tools from PyPI
pip install dgxarley
sglang-test --help
```

## Đọc trước khi chép

- **Dự án thử nghiệm.** Xem lại thiết lập bảo mật và kiểm thử kỹ trước khi dùng thật
- **Một cụm, một mạng.** VLAN và địa chỉ chỉ là ví dụ; switch và tên interface phải khớp hệ thống của bạn
- **Số đo gắn với hệ thống này.** Kết quả lấy từ README, phụ thuộc mô hình và phần cứng
- **Python 3.14.** Gói dgxarley cần Python 3.14 trở lên

## Xem trước bài giới thiệu

[<img src="images/deck-vi.png" alt="Xem trước bài giới thiệu">](dgxarley-vi.pdf)
