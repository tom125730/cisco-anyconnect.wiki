# ocserv + Cisco Secure Client 企业级 VPN 部署 Wiki（裸机版）

> 适用对象  
> - OS：Debian 11 / 12  
> - VPN Server：ocserv（非 Docker）  
> - Client：Cisco Secure Client / AnyConnect  
> - 认证方式：用户名 / 密码（plain）  
> - 策略：全局 VPN + 中国大陆精细分流（APNIC）  

---

## 0. 部署目标说明

- GFW 外流量 → 走 VPN
- 中国大陆流量 → 直连本地网络
- 客户端无需配置路由
- 所有策略由 **服务端下发**
- 支持重启自动恢复
- 支持长期维护与更新

---

## 1. 系统初始化

### 1.1 更新系统

```bash
apt update && apt upgrade -y
1.2 安装必要软件
apt install -y ocserv gnutls-bin iproute2 iptables iptables-persistent curl python3 cron

2. 生成自签 TLS 证书（一次即可）

自签证书无需续期，设置长有效期

cd /etc/ocserv

2.1 CA 模板
cat > ca.tmpl <<EOF
cn = "VPN CA"
ca
cert_signing_key
expiration_days = 3650
EOF

2.2 生成 CA
certtool --generate-privkey --outfile ca-key.pem
certtool --generate-self-signed \
  --load-privkey ca-key.pem \
  --template ca.tmpl \
  --outfile ca-cert.pem

2.3 服务端证书模板
cat > server.tmpl <<EOF
cn = "VPN Server"
organization = "VPN"
tls_www_server
encryption_key
signing_key
expiration_days = 3650
EOF

2.4 生成服务端证书
certtool --generate-privkey --outfile server-key.pem
certtool --generate-certificate \
  --load-privkey server-key.pem \
  --load-ca-certificate ca-cert.pem \
  --load-ca-privkey ca-key.pem \
  --template server.tmpl \
  --outfile server-cert.pem

3. ocserv 核心配置

编辑主配置文件：

nano /etc/ocserv/ocserv.conf

3.1 推荐最小稳定配置
# 监听端口
tcp-port = 21703
udp-port = 0
no-dtls = true

# 认证
auth = "plain[passwd=/etc/ocserv/passwd]"
auth-timeout = 240

# 证书
server-cert = /etc/ocserv/server-cert.pem
server-key  = /etc/ocserv/server-key.pem

# VPN 地址池
ipv4-network = 192.168.1.0
ipv4-netmask = 255.255.255.0

# DNS
dns = 8.8.8.8
dns = 1.1.1.1

# 全流量 VPN
route = default

# 中国大陆精细分流（APNIC）
include = /etc/ocserv/no-route-cn.conf

# 稳定性
max-same-clients = 5
keepalive = 300
dpd = 90

4. 创建 VPN 用户
4.1 创建第一个用户（自动生成 passwd 文件）
ocpasswd -c /etc/ocserv/passwd admin

4.2 查看已有用户名
cut -d: -f1 /etc/ocserv/passwd

5. 中国大陆精细分流（APNIC）
5.1 生成 no-route 表（Python，最稳）
python3 - << 'EOF'
import math, urllib.request

data = urllib.request.urlopen(
    "https://ftp.apnic.net/apnic/stats/apnic/delegated-apnic-latest "
).read().decode()

with open("/etc/ocserv/no-route-cn.conf", "w") as f:
    for line in data.splitlines():
        if "|CN|ipv4|" not in line:
            continue
        _, _, _, ip, count, *_ = line.split("|")
        count = int(count)
        prefix = 32 - int(math.log2(count))
        f.write(f"no-route = {ip}/{prefix}\n")
EOF

5.2 验证
wc -l /etc/ocserv/no-route-cn.conf
head /etc/ocserv/no-route-cn.conf

6. NAT 与转发配置（必须）
6.1 开启内核转发
echo "net.ipv4.ip_forward=1" >> /etc/sysctl.conf
sysctl -p

6.2 添加 NAT（假设出口网卡 eth0）
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE

6.3 保存规则
netfilter-persistent save

7. 启动服务并设置自启
systemctl enable ocserv
systemctl restart ocserv


验证：

systemctl status ocserv
ss -lntp | grep ocserv

8. 客户端连接验证

地址：VPS_IP:21703

用户名 / 密码：上一步创建

首次连接信任证书

验证路由下发

Cisco Secure Client → Statistics → Route Details

应看到：

安全路由：0.0.0.0/0

非安全路由：大量 CN IPv4

9. 网络验证

客户端连接 VPN 后：

curl ip.sb


应显示 VPS 公网 IP

curl myip.ipip.net


应显示国内出口

10. APNIC 分流表自动更新（生产必做）
10.1 更新脚本
nano /usr/local/bin/update-ocserv-cn-route.sh

#!/bin/bash
set -e

TMP="/tmp/no-route-cn.conf"
DST="/etc/ocserv/no-route-cn.conf"

python3 - << 'EOF'
import math, urllib.request

data = urllib.request.urlopen(
    "https://ftp.apnic.net/apnic/stats/apnic/delegated-apnic-latest "
).read().decode()

with open("/tmp/no-route-cn.conf", "w") as f:
    for line in data.splitlines():
        if "|CN|ipv4|" not in line:
            continue
        _, _, _, ip, count, *_ = line.split("|")
        count = int(count)
        prefix = 32 - int(math.log2(count))
        f.write(f"no-route = {ip}/{prefix}\n")
EOF

if ! cmp -s "$TMP" "$DST"; then
    mv "$TMP" "$DST"
    systemctl restart ocserv
fi

chmod +x /usr/local/bin/update-ocserv-cn-route.sh

10.2 定时任务（每月一次）
crontab -e

0 4 1 * * /usr/local/bin/update-ocserv-cn-route.sh

11. 运维常用检查
journalctl -u ocserv -f
occtl show users
iptables -t nat -L POSTROUTING -n -v