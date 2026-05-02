

# 🔥 Forward Proxy Setup using Squid on AWS EC2

This project demonstrates how to set up a **Forward Proxy Server** using Squid on an AWS EC2 instance with:

- IP-based access control
- Domain blocking (YouTube, Facebook, etc.)
- File-based configuration (production style)
- Logging and testing

---

# 📌 Architecture

Client (Mac/Windows) → EC2 (Squid Proxy) → Internet

---

# 🧱 Prerequisites

- AWS EC2 instance (Ubuntu 22.04 recommended)
- Public IP of EC2
- SSH access to EC2
- Your local machine (Mac/Windows)

---

# 🚀 Step 1 — Launch EC2

- OS: Ubuntu
- Open Ports:
  - 22 (SSH)
  - 3128 (Proxy)

---

# 🔐 Step 2 — Connect to EC2

```bash
ssh -i your-key.pem ubuntu@<EC2_PUBLIC_IP>
```

---

# 🔄 Step 3 — Update System

```bash
sudo apt update && sudo apt upgrade -y
```

---

# 📦 Step 4 — Install Squid

```bash
sudo apt install squid -y
```

Verify:
```bash
squid -v
```

---

# 🛡️ Step 5 — Backup Config

```bash
sudo cp /etc/squid/squid.conf /etc/squid/squid.conf.bak
```

---

# 📁 Step 6 — Create Directory

```bash
sudo mkdir -p /etc/squid/lists
```

---

# 🧾 Step 7 — Blocked Sites File

```bash
sudo vim /etc/squid/lists/blocked_sites.txt
```

Add:
```
.facebook.com
.instagram.com
.youtube.com
```

---

# 👤 Step 8 — Allowed IP File

```bash
sudo vim /etc/squid/lists/allowed_ips.txt
```

Add:
```
YOUR_PUBLIC_IP
```

Get IP:
```bash
curl -4 ifconfig.me
```

---

# ⚙️ Step 9 — Configure Squid

```bash
sudo vim /etc/squid/squid.conf
```

Add ABOVE `http_access deny all`:

```bash
acl blocked_sites dstdomain "/etc/squid/lists/blocked_sites.txt"
http_access deny blocked_sites

acl allowed_ips src "/etc/squid/lists/allowed_ips.txt"
http_access allow allowed_ips

http_access deny all
```

---

# 🔁 Step 10 — Restart

```bash
sudo systemctl restart squid
```

---

# ✅ Step 11 — Verify

```bash
sudo systemctl status squid
```

---

# 🔌 Step 12 — Check Port

```bash
sudo netstat -tulnp | grep 3128
```

---

# 🌐 Step 13 — AWS Security Group

Allow:
- Port: 3128
- Source: YOUR_IP/32

---

# 🧪 Step 14 — Test

```bash
curl -x http://<EC2_PUBLIC_IP>:3128 http://example.com
```

---

# 🚫 Step 15 — Blocking Test

```bash
curl -x http://<EC2_PUBLIC_IP>:3128 http://youtube.com
```

---

# 📊 Step 16 — Logs

```bash
sudo tail -f /var/log/squid/access.log
```

---

# ⚠️ Notes

- HTTPS sites may bypass blocking
- SSL Bump needed for full control

---

# 🎯 Outcome

- Working forward proxy
- IP-restricted access
- Domain filtering
