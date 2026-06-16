# 🔐 OpenConnect (AnyConnect) VPN 服务器搭建教程

> OpenConnect VPN Server (ocserv) 搭建与配置完整指南 | A comprehensive guide to setting up and configuring OpenConnect VPN Server (ocserv)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📋 目录 | Table of Contents

- [📋 目录 | Table of Contents](#-目录--table-of-contents)
- [一、概述 | Overview](#一概述--overview)
  - [什么是 OpenConnect / AnyConnect VPN？](#什么是-openconnect--anyconnect-vpn)
  - [工作原理 | How It Works](#工作原理--how-it-works)
  - [适用场景 | Use Cases](#适用场景--use-cases)
- [二、环境准备 | Prerequisites](#二环境准备--prerequisites)
  - [系统要求 | System Requirements](#系统要求--system-requirements)
  - [依赖安装 | Install Dependencies](#依赖安装--install-dependencies)
- [三、原生部署 | Native Deployment](#三原生部署--native-deployment)
  - [步骤 1：编译安装 ocserv | Build and Install ocserv](#步骤-1编译安装-ocserv--build-and-install-ocserv)
  - [步骤 2：生成 CA 与服务器证书 | Generate CA and Server Certificate](#步骤-2生成-ca-与服务器证书--generate-ca-and-server-certificate)
  - [步骤 3：配置 ocserv | Configure ocserv](#步骤-3配置-ocserv--configure-ocserv)
  - [步骤 4：创建用户 | Create Users](#步骤-4创建用户--create-users)
  - [步骤 5：启动服务 | Start the Service](#步骤-5启动服务--start-the-service)
  - [步骤 6：配置防火墙与转发 | Configure Firewall and IP Forwarding](#步骤-6配置防火墙与转发--configure-firewall-and-ip-forwarding)
- [四、Docker 部署 | Docker Deployment](#四docker-部署--docker-deployment)
  - [使用 Docker Compose 一键部署 | One-Click Deploy with Docker Compose](#使用-docker-compose-一键部署--one-click-deploy-with-docker-compose)
  - [配置说明 | Configuration Notes](#配置说明--configuration-notes)
- [五、客户端配置 | Client Configuration](#五客户端配置--client-configuration)
  - [Cisco AnyConnect 客户端 | Cisco AnyConnect Client](#cisco-anyconnect-客户端--cisco-anyconnect-client)
  - [OpenConnect 客户端（Linux） | OpenConnect Client (Linux)](#openconnect-客户端linux--openconnect-client-linux)
- [六、完整配置文件示例 | Full Configuration Example](#六完整配置文件示例--full-configuration-example)
- [七、常用命令速查 | Common Command Reference](#七常用命令速查--common-command-reference)
- [八、高级配置 | Advanced Configuration](#八高级配置--advanced-configuration)
  - [路由推送 | Route Pushing](#路由推送--route-pushing)
  - [多用户管理 | Multi-User Management](#多用户管理--multi-user-management)
  - [连接限制 | Connection Limits](#连接限制--connection-limits)
  - [日志与调试 | Logging and Debugging](#日志与调试--logging-and-debugging)
- [九、常见问题 | FAQ](#九常见问题--faq)
- [☕ 支持 / Support](#-支持--support)

---

## 一、概述 | Overview

### 什么是 OpenConnect / AnyConnect VPN？

**OpenConnect VPN**（又称 ocserv）是一个开源实现，兼容 Cisco AnyConnect VPN 协议。它允许用户通过标准的 SSL/TLS 通道建立安全的 VPN 连接，广泛用于远程办公、企业网络访问及跨境通讯。

**OpenConnect VPN** (also known as ocserv) is an open-source implementation compatible with the Cisco AnyConnect VPN protocol. It allows users to establish secure VPN connections over standard SSL/TLS channels, widely used for remote work, enterprise network access, and cross-border communications.

### 工作原理 | How It Works

```
┌──────────────┐      TLS/DTLS        ┌─────────────────┐
│  AnyConnect   │ ◄──────────────────► │   ocserv Server  │
│  Client       │    UDP 443 / TCP     │   (Port 443)     │
└──────────────┘                       └────────┬────────┘
                                                 │
                                                 ▼
                                          ┌─────────────────┐
                                          │   Internal       │
                                          │   Network        │
                                          └─────────────────┘
```

ocserv 使用 **TLS** 进行控制通道加密，使用 **DTLS** 优化数据通道性能。客户端连接后获得虚拟 IP，通过服务器路由访问内网资源。

ocserv uses **TLS** for control channel encryption and **DTLS** for optimized data channel performance. After connection, clients receive a virtual IP and access internal network resources through the server's routing.

### 适用场景 | Use Cases

| 场景 | Description |
|------|------------|
| 远程办公 | 员工从外部网络安全访问公司内网资源 |
| 跨境访问 | 建立安全的加密隧道访问全球网络资源 |
| 移动办公 | 通过手机/平板 AnyConnect 客户端接入 |
| 站点互联 | 多分支机构通过 VPN 互联 |

---

## 二、环境准备 | Prerequisites

### 系统要求 | System Requirements

| 项目 | Requirement |
|------|------------|
| OS | Ubuntu 20.04+ / Debian 11+ / CentOS 8+ |
| CPU | 1 core minimum, 2+ recommended |
| RAM | 512 MB minimum, 1 GB+ recommended |
| Disk | 1 GB free space |
| Network | Public IP or port forwarding (UDP 443 & TCP 443) |

### 依赖安装 | Install Dependencies

**Debian / Ubuntu:**

```bash
apt update
apt install -y build-essential pkg-config libgnutls28-dev libev-dev \
  libpam0g-dev liblz4-dev libseccomp-dev libreadline-dev \
  libkrb5-dev liboath-dev libtalloc-dev libradcli-dev \
  libprotobuf-c-dev protobuf-c-compiler gperf \
  nuttcp lsof git wget
```

**CentOS / RHEL / Rocky:**

```bash
dnf groupinstall -y "Development Tools"
dnf install -y gnutls-devel libev-devel pam-devel lz4-devel \
  seccomp-devel readline-devel krb5-devel liboath-devel \
  talloc-devel radcli-devel protobuf-c-devel protobuf-c-compiler \
  gperf nuttcp lsof git wget
```

---

## 三、原生部署 | Native Deployment

### 步骤 1：编译安装 ocserv | Build and Install ocserv

```bash
# Download latest stable version
wget -O ocserv.tar.xz https://www.infradead.org/ocserv/download/ocserv-1.3.0.tar.xz
tar -xf ocserv.tar.xz
cd ocserv-1.3.0

# Configure and build
./configure --prefix=/usr --sysconfdir=/etc
make -j$(nproc)
make install

# Verify
ocserv --version
```

> **Note:** You can also use `apt install ocserv` on Debian/Ubuntu, but the version may be outdated. Compiling from source is recommended for the latest features and security fixes.

> **注意：** 在 Debian/Ubuntu 上也可以用 `apt install ocserv` 安装，但版本可能较旧。建议从源码编译以获得最新功能和安全性修复。

### 步骤 2：生成 CA 与服务器证书 | Generate CA and Server Certificate

```bash
# Create certificate directory
mkdir -p /etc/ocserv/certs
cd /etc/ocserv/certs

# Generate CA key and certificate (valid 10 years)
certtool --generate-privkey --outfile ca-key.pem
cat > ca.tmpl <<EOF
cn = "VPN CA"
organization = "My Organization"
serial = 1
expiration_days = 3650
ca
signing_key
cert_signing_key
crl_signing_key
EOF
certtool --generate-self-signed --load-privkey ca-key.pem \
  --template ca.tmpl --outfile ca-cert.pem

# Generate server certificate
certtool --generate-privkey --outfile server-key.pem
cat > server.tmpl <<EOF
cn = "vpn.example.com"
organization = "My Organization"
serial = 2
expiration_days = 3650
signing_key
encryption_key
tls_www_server
dns_name = "vpn.example.com"
EOF
certtool --generate-certificate --load-privkey server-key.pem \
  --load-ca-certificate ca-cert.pem --load-ca-privkey ca-key.pem \
  --template server.tmpl --outfile server-cert.pem

# Set permissions
chmod 600 server-key.pem ca-key.pem
```

> ⚠️ Replace `vpn.example.com` with your actual server domain name. The domain name is critical — the client verifies it during TLS handshake.

> ⚠️ 将 `vpn.example.com` 替换为你的实际服务器域名。域名很关键——客户端会在 TLS 握手时验证它。

### 步骤 3：配置 ocserv | Configure ocserv

```bash
# Copy default config (or download sample)
cp /etc/ocserv/ocserv.conf /etc/ocserv/ocserv.conf.bak
```

编辑 `/etc/ocserv/ocserv.conf`：

```ini
# Authentication method
auth = "plain[passwd=/etc/ocserv/ocpasswd]"

# TCP and UDP port for connections
tcp-port = 443
udp-port = 443

# SSL certificate and key
server-cert = /etc/ocserv/certs/server-cert.pem
server-key = /etc/ocserv/certs/server-key.pem
ca-cert = /etc/ocserv/certs/ca-cert.pem

# Client network setting
ipv4-network = 10.10.10.0
ipv4-netmask = 255.255.255.0
dns = 8.8.8.8
dns = 1.1.1.1

# Routing
route = default

# Compression
compression = true

# Keepalive
keepalive = 30
inactivity-timeout = 3600

# MTU
mtu = 1400

# Security
auth-timeout = 40
min-reauth-time = 300

# Device configuration
device = vpns
output-buffer = 23000

# Disable renegotiation
no-udp = false
cisco-client-compat = true
dtls-legacy = true
```

### 步骤 4：创建用户 | Create Users

```bash
# Create a user (you'll be prompted for password)
ocpasswd -c /etc/ocserv/ocpasswd username

# Create user with explicit password
ocpasswd -c /etc/ocserv/ocpasswd -s username <<< "your_password"

# List all users
cat /etc/ocserv/ocpasswd

# Delete a user
ocpasswd -c /etc/ocserv/ocpasswd -d username

# Lock/unlock user
ocpasswd -c /etc/ocserv/ocpasswd -l username
ocpasswd -c /etc/ocserv/ocpasswd -u username
```

### 步骤 5：启动服务 | Start the Service

**Systemd service method (recommended):**

```bash
cat > /etc/systemd/system/ocserv.service << 'EOF'
[Unit]
Description=OpenConnect SSL VPN server
After=network.target

[Service]
Type=forking
PIDFile=/var/run/ocserv.pid
ExecStart=/usr/sbin/ocserv -c /etc/ocserv/ocserv.conf -f
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

systemctl daemon-reload
systemctl enable ocserv
systemctl start ocserv
systemctl status ocserv
```

**Direct execution:**

```bash
# Run in foreground (for testing)
ocserv -c /etc/ocserv/ocserv.conf -f

# Run as daemon
ocserv -c /etc/ocserv/ocserv.conf
```

### 步骤 6：配置防火墙与转发 | Configure Firewall and IP Forwarding

```bash
# Enable IP forwarding
echo 'net.ipv4.ip_forward = 1' >> /etc/sysctl.conf
sysctl -p

# Configure iptables NAT
iptables -t nat -A POSTROUTING -s 10.10.10.0/24 -o eth0 -j MASQUERADE
iptables -A FORWARD -s 10.10.10.0/24 -j ACCEPT
iptables -A FORWARD -m state --state ESTABLISHED,RELATED -j ACCEPT

# Allow VPN ports
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
iptables -A INPUT -p udp --dport 443 -j ACCEPT

# Save rules
apt install -y iptables-persistent
netfilter-persistent save

# Or on CentOS/RHEL:
# firewall-cmd --add-port=443/tcp --permanent
# firewall-cmd --add-port=443/udp --permanent
# firewall-cmd --add-masquerade --permanent
# firewall-cmd --reload
```

---

## 四、Docker 部署 | Docker Deployment

### 使用 Docker Compose 一键部署 | One-Click Deploy with Docker Compose

Create a project directory:

```bash
mkdir -p ~/ocserv-docker && cd ~/ocserv-docker
```

**docker-compose.yml:**

```yaml
version: '3.8'

services:
  ocserv:
    image: tommylau/ocserv:latest
    container_name: ocserv
    restart: always
    cap_add:
      - NET_ADMIN
    ports:
      - "443:443/tcp"
      - "443:443/udp"
    volumes:
      - ./config:/etc/ocserv
      - ./data:/data
    environment:
      - CA_CN=VPN CA
      - CA_ORG=My Organization
      - CA_DAYS=3650
      - SERVER_CN=vpn.example.com
      - SERVER_DAYS=3650
```

**Init script – generate initial config:**

```bash
#!/bin/bash
# init.sh — Run once to generate certificates and config

# Generate CA and server certificates
docker compose run --rm ocserv ocserv-gen-ca
docker compose run --rm ocserv ocserv-gen-server

# Create user
docker compose run --rm ocserv ocpasswd -c /etc/ocserv/ocpasswd username

echo "Done. Run 'docker compose up -d' to start."
```

```bash
chmod +x init.sh
./init.sh
docker compose up -d
```

### Alternative Docker image: `lvthillo/ocserv`

```yaml
version: '3.8'

services:
  ocserv:
    image: lvthillo/ocserv:latest
    container_name: ocserv
    restart: always
    cap_add:
      - NET_ADMIN
    ports:
      - "443:443/tcp"
      - "443:443/udp"
    volumes:
      - ./ocserv.conf:/etc/ocserv/ocserv.conf
      - ./cert.pem:/etc/ocserv/cert.pem
      - ./key.pem:/etc/ocserv/key.pem
      - ./ca.pem:/etc/ocserv/ca.pem
      - ./ocpasswd:/etc/ocserv/ocpasswd
    sysctls:
      - net.ipv4.ip_forward=1
```

### 配置说明 | Configuration Notes

| Parameter | Description | Default |
|-----------|-------------|---------|
| `cap_add: NET_ADMIN` | Required for VPN routing within container | — |
| `ports 443` | Both TCP and UDP must be mapped | — |
| `sysctls` | IP forwarding inside container | `net.ipv4.ip_forward=1` |
| `volumes` | Persist config and certificates | — |

---

## 五、客户端配置 | Client Configuration

### Cisco AnyConnect 客户端 | Cisco AnyConnect Client

**Windows / macOS:**

1. Download Cisco AnyConnect Secure Mobility Client from Cisco's website
2. Open AnyConnect and enter the server domain or IP: `https://vpn.example.com`
3. Click **Connect**
4. Enter username and password
5. Connected!

**iOS / Android:**

1. Download "Cisco AnyConnect" from App Store / Google Play
2. Open the app → **Add VPN Connection**
3. Server: `vpn.example.com` (or IP)
4. Port: `443`
5. Protocol: **Automatic**
6. Save and connect

### OpenConnect 客户端（Linux） | OpenConnect Client (Linux)

```bash
# Install openconnect
apt install -y openconnect

# Connect (interactive password prompt)
openconnect vpn.example.com:443

# Connect with username and password
echo "your_password" | openconnect -u username --passwd-on-stdin vpn.example.com:443

# Connect with CA certificate verification
openconnect --cafile /path/to/ca-cert.pem vpn.example.com:443

# Disconnect
# Press Ctrl+C or kill the process

# Scripted connect/disconnect
cat > vpn-connect.sh << 'EOF'
#!/bin/bash
VPN_SERVER="vpn.example.com"
VPN_USER="username"
VPN_PASS="your_password"

echo "$VPN_PASS" | openconnect -u "$VPN_USER" --passwd-on-stdin \
  --background "$VPN_SERVER:443"

# Wait for connection
sleep 3
ip addr show tun0 2>/dev/null || echo "Tunnel not ready"
EOF

chmod +x vpn-connect.sh
./vpn-connect.sh
```

---

## 六、完整配置文件示例 | Full Configuration Example

Here is a complete production-ready `/etc/ocserv/ocserv.conf`:

```ini
# Authentication
auth = "plain[passwd=/etc/ocserv/ocpasswd]"
# auth = "pam"
# auth = "radius[config=/etc/radcli/radiusclient.conf]"

# Port configuration
tcp-port = 443
udp-port = 443

# SSL/TLS configuration
server-cert = /etc/ocserv/certs/server-cert.pem
server-key = /etc/ocserv/certs/server-key.pem
ca-cert = /etc/ocserv/certs/ca-cert.pem

# Performance
tls-priorities = "NORMAL:%SERVER_PRECEDENCE:%COMPAT:-VERS-SSL3.0"
min-version = 1.2
max-version = 1.3
keepalive = 30
inactivity-timeout = 3600
session-timeout = 86400
mobile-dpd-timeout = 90

# Network
ipv4-network = 10.10.10.0
ipv4-netmask = 255.255.255.0
ipv4-network-gateway = 10.10.10.1
dns = 8.8.8.8
dns = 1.1.1.1
dns = 208.67.222.222
mtu = 1400

# Routing - push all traffic through VPN
# route = default

# Or push specific routes:
route = 192.168.1.0/255.255.255.0
# route = 10.0.0.0/255.0.0.0
# no-route = 192.168.0.0/255.255.0.0

# Compression
compression = true
prefer-dtls = true

# Device
device = vpns
output-buffer = 23000
tun-mtu = 1500

# Security
auth-timeout = 40
min-reauth-time = 300
deny-roaming = false
cisco-client-compat = true
dtls-legacy = true

# Rate limiting
rx-data-per-sec = 0
tx-data-per-sec = 0
max-same-clients = 2

# Logging
syslog = daemon
# debug = true
# verbose = true

# User profile
user-profile = /etc/ocserv/profile.xml

# Reconnection
rekey-time = 172800
rekey-method = ssl
```

**Profile XML** (`/etc/ocserv/profile.xml`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<AnyConnectProfile>
  <ClientInitialization>
    <UseStartBeforeLogon>false</UseStartBeforeLogon>
    <AutomaticCertSelection>true</AutomaticCertSelection>
    <ShowPreConnectMessage>false</ShowPreConnectMessage>
    <CertificateStore>All</CertificateStore>
    <CertificateStoreOverride>false</CertificateStoreOverride>
    <ProxySettings>Native</ProxySettings>
    <AllowLocalProxyConnections>true</AllowLocalProxyConnections>
  </ClientInitialization>
  <ServerList>
    <HostEntry>
      <HostName>VPN Server</HostName>
      <HostAddress>vpn.example.com</HostAddress>
      <UserGroup>All Users</UserGroup>
    </HostEntry>
  </ServerList>
</AnyConnectProfile>
```

---

## 七、常用命令速查 | Common Command Reference

| 命令 | Description |
|------|-------------|
| `systemctl start ocserv` | Start the ocserv service |
| `systemctl stop ocserv` | Stop ocserv |
| `systemctl restart ocserv` | Restart ocserv |
| `systemctl status ocserv` | Check service status |
| `systemctl enable ocserv` | Enable auto-start on boot |
| `ocserv -c /etc/ocserv/ocserv.conf -f` | Run in foreground (debug) |
| `killall -HUP ocserv` | Reload configuration without restart |
| `ocpasswd -c /etc/ocserv/ocpasswd user` | Create/update user password |
| `ocpasswd -d user` | Delete user |
| `ocpasswd -l user` | Lock user account |
| `ocpasswd -u user` | Unlock user account |
| `iptables -t nat -L -n` | View NAT rules |
| `ip addr show vpns` | Check VPN interface |
| `tail -f /var/log/syslog \| grep ocserv` | Monitor ocserv logs |
| `ss -tulpn \| grep 443` | Check port 443 listeners |
| `tcpdump -i eth0 port 443` | Capture VPN traffic (debug) |
| `openconnect -b vpn.example.com` | Connect from Linux client |
| `occtl show users` | Show connected users (occtl) |
| `occtl disconnect user <id>` | Kick a connected user |

---

## 八、高级配置 | Advanced Configuration

### 路由推送 | Route Pushing

Instead of sending all traffic, push only specific routes:

```ini
# Push internal network routes
route = 192.168.0.0/255.255.0.0
route = 10.0.0.0/255.0.0.0
route = 172.16.0.0/255.240.0.0

# Exclude certain destinations from VPN
no-route = 10.10.0.0/255.255.0.0
```

### 多用户管理 | Multi-User Management

```bash
# Batch create users
for user in alice bob charlie; do
    echo "${user}:password123" | ocpasswd -c /etc/ocserv/ocpasswd $user
done

# Users can be organized into groups (requires PAM or RADIUS)
# In ocserv.conf:
# auth = "plain[passwd=/etc/ocserv/ocpasswd, group=staff]"
```

### 连接限制 | Connection Limits

```ini
# Per-user connection limits
max-same-clients = 2          # Max concurrent sessions per user
max-clients = 128              # Total max clients
rate-limit-ms = 100            # Minimum interval between connections (ms)

# Bandwidth limiting
rx-data-per-sec = 1024000      # 1 MB/s receive
tx-data-per-sec = 512000       # 512 KB/s transmit
```

### 日志与调试 | Logging and Debugging

```bash
# Enable debug logging in ocserv.conf
debug = true
verbose = true

# Monitor connections
occtl -s /var/run/ocserv.socket

# In occtl interactive mode:
> status          # Server status
> show users      # Connected users
> show ip <user>  # Show user IP
> disconnect <id> # Kick user
> help            # All commands
> quit            # Exit

# Watch live sessions
watch -n 1 'occtl show users'
```

---

## 九、常见问题 | FAQ

### Q1: 客户端连接时报 "Certificate verification failed"

**Solution:** Ensure the server certificate's CN matches the domain/IP the client connects to. You may need to distribute the CA certificate to clients, or temporarily disable verification for testing:

```bash
# Linux client - bypass verification (not recommended for production)
openconnect --no-cert-check vpn.example.com:443
```

### Q2: 连接成功但没有网络 | Connected but no internet access

1. Check IP forwarding: `sysctl net.ipv4.ip_forward` should be `1`
2. Check NAT rules: `iptables -t nat -L -n`
3. Check routing table on the VPN server
4. Verify DNS settings in ocserv.conf

### Q3: UDP (DTLS) 连接失败，回退到 TCP | DTLS fails, falls back to TCP

```bash
# On server, verify DTLS availability
occtl show dtls

# Ensure firewall allows UDP 443
# May need to set in config:
# dtls-legacy = true
# prefer-dtls = true
```

### Q4: ocserv 启动失败 | ocserv fails to start

```bash
# Check for detailed errors
ocserv -c /etc/ocserv/ocserv.conf -f

# Common causes:
# - Port 443 already in use (check with: ss -tulpn | grep 443)
# - Missing certificates or wrong permissions
# - SELinux blocking (check: ausearch -m avc -ts recent)
```

### Q5: 如何修改端口 | How to change the port

```ini
# Edit ocserv.conf
tcp-port = 8443
udp-port = 8443
```

Then update firewall rules and client connection settings accordingly.

### Q6: 客户端频繁掉线 | Frequent disconnections

```ini
# In ocserv.conf, increase keepalive and timeout values
keepalive = 10
inactivity-timeout = 7200
mobile-dpd-timeout = 60
```

### Q7: Docker 部署下端口冲突 | Port conflict in Docker

```bash
# Change host-side port mapping
ports:
  - "8443:443/tcp"
  - "8443:443/udp"
```

---

## ☕ 支持 / Support

如果这个教程对你有帮助，欢迎请我喝杯咖啡：

**USDT (TRC20)**

```
TVbQerV1SF4MXB1JCcAzQxarewHwEPYTKm
```
