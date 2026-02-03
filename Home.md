Welcome to the cisco-anyconnect wiki!
# ocserv 运维管理命令速查表（裸机版）

> 适用环境  
> - OS：Debian / Ubuntu  
> - 服务端：ocserv（plain 认证）  
> - 客户端：Cisco Secure Client / AnyConnect  
> - 用户文件：/etc/ocserv/passwd  

---

## 1. 服务管理（systemd）

### 启动 ocserv
```bash
systemctl start ocserv
