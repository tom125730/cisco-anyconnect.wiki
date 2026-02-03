Welcome to the cisco-anyconnect wiki!
# ocserv 运维管理命令速查表（裸机版）

> 适用环境  
> - OS：Debian / Ubuntu  
> - 服务端：ocserv（plain 认证）  
> - 客户端：Cisco Secure Client / AnyConnect  
> - 用户文件：/etc/ocserv/passwd  

---

# 1. 服务管理（systemd）

# 启动 ocserv
```bash
systemctl start ocserv

#停止 ocserv
systemctl stop ocserv

#重启 ocserv（修改配置后必用）
systemctl restart ocserv

#重载配置（不推荐，部分配置不生效）
systemctl reload ocserv

#查看服务状态（第一排错命令）
systemctl status ocserv

##2. 日志与排错（journalctl）
实时查看日志（排错必开）
journalctl -u ocserv -f

查看最近 100 行日志
journalctl -u ocserv -n 100

查看最近 10 分钟的日志
journalctl -u ocserv --since "10 minutes ago"

3. 用户管理（plain 认证）

用户数据库文件：/etc/ocserv/passwd
密码以 hash 形式存储，无法查看明文

查看已有用户名（不泄露密码）
cut -d: -f1 /etc/ocserv/passwd

添加用户
ocpasswd -c /etc/ocserv/passwd alice


交互示例：

Enter password:
Re-enter password:

修改用户密码
ocpasswd -c /etc/ocserv/passwd alice

删除用户
ocpasswd -c /etc/ocserv/passwd -d alice

锁定用户（保留账号但禁止登录）
ocpasswd -c /etc/ocserv/passwd -l alice

解锁用户
ocpasswd -c /etc/ocserv/passwd -u alice

4. 在线用户 / 会话管理（occtl）
查看当前在线用户（最常用）
occtl show users


示例输出：

ID: 1
Username: alice
IP: 192.168.1.10

踢掉指定用户（按用户名）
occtl disconnect user alice

按会话 ID 踢用户
occtl disconnect id 1

查看所有活动会话
occtl show sessions

查看某个会话的详细信息（调试）
occtl show session 1

5. 网络 / 路由 / NAT 相关
查看 ocserv 监听端口
ss -lntp | grep ocserv

查看 VPN 接口（通常为 tun0）
ip addr | grep tun

查看 NAT 是否生效
iptables -t nat -L POSTROUTING -n -v


典型规则：

MASQUERADE  all  --  192.168.1.0/24  0.0.0.0/0

手动添加 NAT（示例）
iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o eth0 -j MASQUERADE

保存防火墙规则
netfilter-persistent save

6. 配置文件速查
主配置文件
/etc/ocserv/ocserv.conf

用户数据库
/etc/ocserv/passwd

中国大陆精细分流表（APNIC）
/etc/ocserv/no-route-cn.conf

快速检查关键配置项
grep -E '^(auth|route|no-route|include)' /etc/ocserv/ocserv.conf

7. 分流表维护（APNIC）
手动运行分流更新脚本
/usr/local/bin/update-ocserv-cn-route.sh

查看定时任务（cron）
crontab -l

8. 常见运维组合拳（实战）
用户连不上 VPN
journalctl -u ocserv -n 50
occtl show users

修改配置并验证
nano /etc/ocserv/ocserv.conf
systemctl restart ocserv
ss -lntp | grep ocserv

查看在线用户 + 实时日志
occtl show users
journalctl -u ocserv -f