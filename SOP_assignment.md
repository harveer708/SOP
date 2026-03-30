
# Standard Operating Procedure (SOP)
## Setup of Virtual Linux Server for Web Application Testing

Instructor: Felix  
Date: March 2026  
Author: Harveer Singh 

---

## 1. PURPOSE
The purpose of this SOP is to provide a clear and standardized procedure to set up a virtual Linux server environment for web application testing.  
The expected outcome is a fully functional, secure, and properly configured Linux-based web server that supports application deployment, testing, and validation.

---

## 2. SCOPE / OBJECTIVES
This SOP applies to:
- Students
- System Administrators
- Developers

### Objectives:
- Create a virtual machine using virtualization software
- Install and configure Linux OS (Ubuntu Server 22.04)
- Set up networking (static IP)
- Install required web server software (Apache, MySQL, PHP)
- Deploy and test a web application
- Ensure system security and accessibility

---

## 3. ACCOUNTABILITY MATRIX

| Task | Responsible | Emergency Contact | Non-Emergency | Approval |
|------|------------|------------------|--------------|----------|
| VM Creation | System Administrator | IT Support | Help Desk | IT Manager |
| OS Installation | System Administrator | IT Support | Help Desk | IT Manager |
| Software Setup | DevOps / Admin | IT Support | Help Desk | Team Lead |
| Testing | QA Team | QA Lead | QA Team | QA Manager |
| Documentation | Student / Admin | Instructor | Instructor | Instructor |

---

## 4. REVISION HISTORY

| Version | Date | Author | Changes |
|--------|------|--------|--------|
| 1.0 | March 2026 | Harveer Singh | Initial SOP creation |
| 1.1 | TBD | TBD | Future updates |

---

## 5. APPROVAL TABLE

| Version | Date | Name | Role |
|--------|------|------|------|
| 1.0 | March 2026 | Harveer Singh | Author |
| 1.0 | March 2026 | Instructor Felix | Reviewer |
| 1.0 | March 2026 | Course Department | Approver |

---

## 6. DEFINITIONS

- VM: Virtual Machine  
- LAMP Stack: Linux, Apache, MySQL, PHP  
- Static IP: Fixed IP address assigned manually  
- UFW: Uncomplicated Firewall  

---

## 7. SYSTEM REQUIREMENTS

### Hardware:
- RAM: Minimum 8 GB (Recommended 16 GB)
- Storage: Minimum 50 GB
- CPU: 2 cores minimum

### Software:
- VirtualBox / VMware
- Ubuntu Server 22.04 ISO
- Internet connection

---

## 8. PROCEDURE STEPS

### Step 1: Pre-Setup Planning
- Identify purpose: Web application testing
- Define resources (RAM, CPU, Storage)
- Download Ubuntu Server ISO

---

### Step 2: Create Virtual Machine
1. Open VirtualBox / VMware
2. Click **New Virtual Machine**
3. Configure:
   - Name: Web-Test-Server
   - Type: Linux (Ubuntu 64-bit)
   - RAM: 4 GB+
   - CPU: 2 cores
4. Create disk:
   - Type: VDI
   - Size: 50 GB

---

### Step 3: Install Linux OS
1. Attach Ubuntu ISO
2. Start VM
3. Follow installation:
   - Language: English
   - Username: admin
   - Password: strong password
4. Reboot after installation

---

### Step 4: Configure Network (Static IP)
Edit configuration:
```bash
sudo nano /etc/netplan/00-installer-config.yaml
````

Add:

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses: [192.168.1.100/24]
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

Apply:

```bash
sudo netplan apply
```

---

### Step 5: Update System

```bash
sudo apt update && sudo apt upgrade -y
```

---

### Step 6: Install Web Server (LAMP Stack)

```bash
sudo apt install apache2 mysql-server php libapache2-mod-php php-mysql -y
```

---

### Step 7: Configure Firewall

```bash
sudo ufw allow OpenSSH
sudo ufw allow 'Apache Full'
sudo ufw enable
```

---

### Step 8: Deploy Test Web Application

```bash
cd /var/www/html
sudo git clone https://github.com/sample/web-app.git
sudo chown -R www-data:www-data /var/www/html
```

---

### Step 9: Configure Database

```bash
sudo mysql_secure_installation
```

```sql
CREATE DATABASE testdb;
CREATE USER 'testuser'@'localhost' IDENTIFIED BY 'password';
GRANT ALL PRIVILEGES ON testdb.* TO 'testuser'@'localhost';
FLUSH PRIVILEGES;
```

---

### Step 10: Testing & Verification

* Open browser: [http://192.168.1.100](http://192.168.1.100)
* Verify Apache page
* Test database connection
* Check application functionality

---

## 9. SECURITY CONSIDERATIONS

* Use strong passwords
* Disable root SSH login
* Enable firewall
* Keep system updated
* Backup VM regularly

---

## 10. TROUBLESHOOTING

| Issue                | Solution                       |
| -------------------- | ------------------------------ |
| Cannot access server | Check IP & firewall            |
| Apache not working   | sudo systemctl restart apache2 |
| MySQL error          | Check credentials & service    |

---

## 11. REFERENCES

* Ubuntu Documentation
* Apache Official Docs
* MySQL Documentation

---

## 12. CONCLUSION

This SOP ensures a structured and repeatable method to deploy a virtual Linux server for web application testing, improving consistency, efficiency, and system reliability.



