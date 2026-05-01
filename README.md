# 🖥️ Nagios Network Monitoring System

![Nagios](https://img.shields.io/badge/Nagios-Core%204.5.3-brightgreen?style=for-the-badge&logo=linux)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-11-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![SNMP](https://img.shields.io/badge/Protocol-SNMP%20v2c-blue?style=for-the-badge)
![HTTP](https://img.shields.io/badge/Protocol-HTTP-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)

> **Đồ án môn học:** Quản trị mạng và hệ thống – NT132.Q11.ANTT
> **Trường:** Đại học Công nghệ Thông tin – ĐHQG-HCM
> **Nhóm:** 10

---

## 📌 Giới thiệu

Dự án này triển khai **Nagios Core** như một hệ thống giám sát mạng tập trung, có khả năng theo dõi đồng thời nhiều loại host và dịch vụ khác nhau trong hạ tầng mạng nội bộ.

Hai mục tiêu giám sát chính:

- 🪟 **Giám sát máy chủ Windows** thông qua giao thức **SNMP v2c** – thu thập thông tin CPU, RAM, Disk, Uptime và mô tả hệ thống từ xa.
- 🌐 **Giám sát Ubuntu Web Server** thông qua giao thức **HTTP** – kiểm tra trạng thái website, mã phản hồi và thời gian phản hồi theo chu kỳ.

Hệ thống phát hiện sự cố theo thời gian thực và hiển thị trạng thái trực quan qua **Nagios Web Interface**.

---

## 🏗️ Mô hình kiến trúc

```
┌─────────────────────────────────────────────┐
│           NAGIOS MONITORING SERVER           │
│         Ubuntu – 192.168.91.130              │
│              (Nagios Core 4.5.3)             │
└────────────────┬────────────────┬────────────┘
                 │                │
        SNMP v2c │                │ HTTP check_http
        UDP :161 │                │ TCP :8000
                 │                │
   ┌─────────────▼──┐    ┌────────▼───────────┐
   │  Windows PC    │    │  Ubuntu Webserver  │
   │ 192.168.91.1   │    │  192.168.91.131    │
   │ (SNMP Service) │    │ (Python HTTP :8000)│
   └────────────────┘    └────────────────────┘

Tất cả 3 máy nằm trong cùng VMware VMnet8 (NAT)
```

---

## Tính năng giám sát

### 🪟 Windows Host (via SNMP)

| Dịch vụ           | Plugin         | OID                    |
| ------------------- | -------------- | ---------------------- |
| Ping / Connectivity | `check_ping` | –                     |
| System Description  | `check_snmp` | `.1.3.6.1.2.1.1.1.0` |
| System Uptime       | `check_snmp` | `.1.3.6.1.2.1.1.3.0` |
| Disk Usage (ổ F)   | `check_snmp` | OID disk               |

### 🌐 Ubuntu Webserver (via HTTP)

| Dịch vụ           | Plugin         | Kiểm tra               |
| ------------------- | -------------- | ----------------------- |
| Ping / Connectivity | `check_ping` | Packet loss, RTA        |
| HTTP Status         | `check_http` | Status code 200/404/500 |
| Response Time       | `check_http` | Thời gian phản hồi   |

### 🖥️ Trạng thái hiển thị

| Màu sắc | Trạng thái | Ý nghĩa                               |
| --------- | ------------ | --------------------------------------- |
| 🟢 Xanh   | `OK`       | Dịch vụ hoạt động bình thường   |
| 🟡 Vàng  | `WARNING`  | Cần chú ý, ngưỡng cảnh báo       |
| 🔴 Đỏ   | `CRITICAL` | Dịch vụ gặp sự cố nghiêm trọng   |
| ⚫ Xám   | `UNKNOWN`  | Không xác định được trạng thái |

---

## 🧪 Kịch bản kiểm thử

| # | Kịch bản             | Hành động                    | Kết quả mong đợi                      |
| - | ---------------------- | ------------------------------- | ----------------------------------------- |
| 1 | Windows bình thường | SNMP Service `RUNNING`        | Tất cả service `OK` 🟢                |
| 2 | Tắt SNMP Service      | Stop SNMP Service trên Windows | `CRITICAL` – SNMP Uptime & sysDescr 🔴 |
| 3 | Stress ổ đĩa        | Lấp đầy ổ F                 | `CRITICAL` – Disk usage 🔴             |
| 4 | Web bình thường     | Python HTTP server `RUNNING`  | HTTP service `OK` 🟢                    |
| 5 | Tắt Webserver         | `Ctrl+C` dừng Python server  | `CRITICAL` – Connection Refused 🔴     |

---

## 📁 Cấu trúc thư mục

```
nagios-monitoring/
│
├── 📂 configs/                    # Toàn bộ file cấu hình Nagios
│   ├── windows.cfg                # Cấu hình host & service cho Windows (SNMP)
│   ├── webserver.cfg              # Cấu hình host & service cho Ubuntu Webserver
│   └── nagios.cfg.patch           # Các dòng cfg_file= cần thêm vào nagios.cfg
│
├── 📂 docs/                       # Tài liệu báo cáo đồ án
│   └── BaoCao_Nagios_NT132.md     # Báo cáo đầy đủ định dạng Markdown
│
├── 📂 images/                     # Ảnh chụp màn hình minh họa
│   ├── snmp-windows-config.png
│   ├── nagios-dashboard.png
│   ├── nagios-host-status.png
│   ├── scenario-snmp-critical.png
│   ├── scenario-disk-critical.png
│   └── scenario-http-critical.png
│
└── README.md                      # File này
```

---

## ⚙️ Yêu cầu hệ thống

| Thành phần   | Phiên bản / Yêu cầu   |
| -------------- | ------------------------- |
| Nagios Core    | 4.5.3                     |
| Nagios Plugins | 2.4.3                     |
| Ubuntu Server  | 22.04 LTS                 |
| Apache2 + PHP  | Đi kèm Ubuntu           |
| SNMP Tools     | `sudo apt install snmp` |
| Windows        | 10/11 với SNMP Service   |

---

## 🚀 Hướng dẫn triển khai nhanh

```bash
# 1. Cài đặt dependencies trên Ubuntu (Nagios Server)
sudo apt update
sudo apt install apache2 php gcc make libgd-dev snmp -y

# 2. Tạo user Nagios
sudo useradd nagios
sudo usermod -aG nagcmd nagios www-data

# 3. Biên dịch và cài đặt Nagios Core
tar -zxvf nagios-4.5.3.tar.gz && cd nagios-4.5.3
./configure --with-command-group=nagcmd
make all && sudo make install
sudo make install-daemoninit && sudo make install-commandmode && sudo make install-config

# 4. Cài đặt Plugins
tar -zxvf nagios-plugins-2.4.3.tar.gz && cd nagios-plugins-2.4.3
./configure --with-nagios-user=nagios --with-nagios-group=nagios
make && sudo make install

# 5. Copy file cấu hình từ repo này
sudo cp configs/windows.cfg   /usr/local/nagios/etc/objects/
sudo cp configs/webserver.cfg /usr/local/nagios/etc/objects/

# 6. Thêm 2 dòng cfg_file vào nagios.cfg (xem configs/nagios.cfg.patch)

# 7. Kiểm tra cấu hình và khởi động
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
sudo systemctl restart nagios
```

---

## 🔍 Kiểm tra kết nối SNMP

```bash
# Test từ Ubuntu Nagios Server đến Windows PC
snmpwalk -v2c -c public 192.168.91.1 .1.3.6.1.2.1.1.1.0

# Output mong đợi:
# iso.3.6.1.2.1.1.1.0 = STRING: "Hardware: Intel64 Family 6 ... Windows Version 6.3 ..."
```

---

## 👨‍💻 Thành viên nhóm

| STT | Họ và Tên       | MSSV     | Vai trò                                 |
| --- | ------------------ | -------- | ---------------------------------------- |
| 1   | Đào Đức Thịnh | 23521495 | Triển khai Nagios Core, cấu hình SNMP |
| 2   | Trần Hồng Quân  | 23521271 | Cấu hình Webserver, viết báo cáo    |

---

## 📚 Tài liệu tham khảo

- [Nagios Core Documentation](https://www.nagios.org/documentation/)
- [Nagios Plugins](https://www.nagios-plugins.org/)
- [SNMP OID Reference](http://www.oidview.com/mibs/0/RFC1213-MIB.html)

---

<div align="center">
  <sub>Đồ án môn NT132 – Nhóm 10 – UIT ĐHQG-HCM</sub>
</div>
