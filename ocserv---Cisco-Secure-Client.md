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
