# NT532 — Hệ thống IoT tương tác giọng nói đa ngôn ngữ (Raspberry Pi & Edge AI)

> **Đồ án môn học:** *NT532 – Công nghệ Internet of Things hiện đại* (UIT – VNUHCM)  
> **Sinh viên thực hiện:** Nguyễn Tiến Phát (`23521147`) · **GVHD:** TS. Huỳnh Văn Đặng

## Tổng quan đề tài

Hệ thống hỗ trợ tương tác và điều khiển thiết bị IoT bằng giọng nói **đa ngôn ngữ (Tiếng Việt, Tiếng Anh, Tiếng Nhật)** theo mô hình lai **Edge – Cloud – Client**:

- **Xử lý tại biên (Raspberry Pi 4B):** Thực thi độc lập qua mạng LAN với mô hình phân loại ngôn ngữ **1D / 2D Log-Mel CNN** và **Faster-Whisper `tiny int8`**.
- **Xử lý trên đám mây (Kubernetes k0s + AWS ALB):** Tách rời **Frontend (Nginx)** và **Backend (FastAPI)** phi trạng thái với **Faster-Whisper `small int8`**, **HPA (`1 → 3` pod)** trên 3 nút worker, **PostgreSQL (PVC)**, **Mosquitto MQTT**, **WebSocket** và đồng bộ **Firebase Firestore**.
- **Đa nền tảng & DevOps khép kín:** Web Dashboard (*Royal Indigo*), ứng dụng Android Flutter, tự động hóa hạ tầng bằng **Terraform + Ansible**, giám sát **Prometheus/Grafana** và **GitHub Actions CI**.

---

## Kiến trúc tổng thể hệ thống

<p align="center">
  <img src="../assets/overall_architecture.png" alt="Kiến trúc tổng thể hệ thống Voice IoT" width="95%" />
</p>

## Kiến trúc hạ tầng AWS & Cụm Kubernetes k0s

<p align="center">
  <img src="../assets/aws_infra_arch.png" alt="Kiến trúc hạ tầng AWS VPC, OpenVPN, cụm k0s và giám sát" width="92%" />
</p>

---

## Giao diện Web Dashboard & Ứng dụng Mobile Flutter

### Web Dashboard (*Royal Indigo* — Nginx + FastAPI)
<table>
  <tr>
    <td align="center" width="50%">
      <img src="../assets/web_login.png" alt="Web Login Royal Indigo" width="100%" /><br/>
      <sub><b>Màn hình đăng nhập</b> (PBKDF2 Auth trên PostgreSQL)</sub>
    </td>
    <td align="center" width="50%">
      <img src="../assets/web_dashboard.png" alt="Web Dashboard Royal Indigo" width="100%" /><br/>
      <sub><b>Bảng điều khiển</b> (Upload WAV, Live WebSocket & Lịch sử)</sub>
    </td>
  </tr>
</table>

### Ứng dụng Di động Flutter (Android)
<table>
  <tr>
    <td align="center" width="66%">
      <img src="../assets/mobile_light_vi.jpg" alt="Flutter Mobile App Light Vietnamese" width="100%" /><br/>
      <sub><b>Giao diện chính</b> (Nhận diện · Ghi âm 16 kHz · Cài đặt Pi Edge / Cloud ALB)</sub>
    </td>
    <td align="center" width="34%">
      <img src="../assets/mobile_playback_pi.png" alt="Flutter Mobile Edge Pi Playback" width="75%" /><br/>
      <sub><b>Phát lại WAV cục bộ</b> & lịch sử chế độ Raspberry Pi Edge</sub>
    </td>
  </tr>
</table>

---

## Danh mục các phân hệ mã nguồn

*Xem hướng dẫn cài đặt, cấu hình chi tiết và kết quả thực nghiệm tại từng repository tương ứng:*

| Phân hệ / Thành phần | Repository | Mô tả ngắn gọn |
| :--- | :--- | :--- |
| **Mô hình CNN & Edge AI (Raspberry Pi)** | [`voice-iot-edge`](https://github.com/NT532-R12/voice-iot-edge) | Huấn luyện 1D/2D CNN (`google/fleurs`), dịch vụ suy luận tại biên trên Pi 4B, kịch bản kiểm thử tải k6. |
| **Backend API & Kubernetes Manifests** | [`voice-iot-backend`](https://github.com/NT532-R12/voice-iot-backend) | FastAPI phi trạng thái, PostgreSQL, Mosquitto MQTT, WebSocket, Firebase sync, manifest k0s & HPA. |
| **Giao diện Web Dashboard** | [`voice-iot-frontend`](https://github.com/NT532-R12/voice-iot-frontend) | Web UI *Royal Indigo* đóng gói Nginx kèm reverse proxy `/api/` và `/ws/updates`. |
| **Ứng dụng Di động Android** | [`voice-iot-mobile-app`](https://github.com/NT532-R12/voice-iot-mobile-app) | Ứng dụng Flutter thu âm 16 kHz mono, phát lại WAV cục bộ, chuyển đổi Pi Edge / Cloud ALB. |
| **Hạ tầng đám mây AWS (IaC)** | [`terraform-hub`](https://github.com/NT532-R12/terraform-hub) | Terraform cấp phát AWS VPC, Subnets, EC2 Controller/Worker/Monitor, OpenVPN Bastion & ALB. |
| **Tự động hóa k0s & Giám sát** | [`ansible-hub`](https://github.com/NT532-R12/ansible-hub) | Ansible playbook cấu hình OpenVPN, dựng cụm k0s 3 worker, Nginx Ingress & Prometheus/Grafana. |
| **Báo cáo đồ án môn học** | [`Final-Report-PhatNT`](https://github.com/NT532-R12/Final-Report-PhatNT) | Mã nguồn LaTeX, biểu đồ thực nghiệm và tài liệu báo cáo đồ án NT532. |
