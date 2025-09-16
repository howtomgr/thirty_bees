# thirty-bees Installation Guide

thirty-bees is a free and open-source e-commerce platform. thirty bees provides e-commerce platform forked from PrestaShop

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 2+ cores
  - RAM: 2GB minimum
  - Storage: 10GB for data
  - Network: HTTP/HTTPS
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 80 (default thirty-bees port)
  - None
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install thirty-bees
sudo dnf install -y thirty_bees

# Enable and start service
sudo systemctl enable --now thirty-bees

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Verify installation
thirty-bees --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install thirty-bees
sudo apt install -y thirty_bees

# Enable and start service
sudo systemctl enable --now thirty-bees

# Configure firewall
sudo ufw allow 80

# Verify installation
thirty-bees --version
```

### Arch Linux

```bash
# Install thirty-bees
sudo pacman -S thirty_bees

# Enable and start service
sudo systemctl enable --now thirty-bees

# Verify installation
thirty-bees --version
```

### Alpine Linux

```bash
# Install thirty-bees
apk add --no-cache thirty_bees

# Enable and start service
rc-update add thirty-bees default
rc-service thirty-bees start

# Verify installation
thirty-bees --version
```

### openSUSE/SLES

```bash
# Install thirty-bees
sudo zypper install -y thirty_bees

# Enable and start service
sudo systemctl enable --now thirty-bees

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Verify installation
thirty-bees --version
```

### macOS

```bash
# Using Homebrew
brew install thirty_bees

# Start service
brew services start thirty_bees

# Verify installation
thirty-bees --version
```

### FreeBSD

```bash
# Using pkg
pkg install thirty_bees

# Enable in rc.conf
echo 'thirty-bees_enable="YES"' >> /etc/rc.conf

# Start service
service thirty-bees start

# Verify installation
thirty-bees --version
```

### Windows

```bash
# Using Chocolatey
choco install thirty_bees

# Or using Scoop
scoop install thirty_bees

# Verify installation
thirty-bees --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/thirty_bees

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
thirty-bees --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable thirty-bees

# Start service
sudo systemctl start thirty-bees

# Stop service
sudo systemctl stop thirty-bees

# Restart service
sudo systemctl restart thirty-bees

# Check status
sudo systemctl status thirty-bees

# View logs
sudo journalctl -u thirty-bees -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add thirty-bees default

# Start service
rc-service thirty-bees start

# Stop service
rc-service thirty-bees stop

# Restart service
rc-service thirty-bees restart

# Check status
rc-service thirty-bees status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'thirty-bees_enable="YES"' >> /etc/rc.conf

# Start service
service thirty-bees start

# Stop service
service thirty-bees stop

# Restart service
service thirty-bees restart

# Check status
service thirty-bees status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start thirty_bees
brew services stop thirty_bees
brew services restart thirty_bees

# Check status
brew services list | grep thirty_bees
```

### Windows Service Manager

```powershell
# Start service
net start thirty-bees

# Stop service
net stop thirty-bees

# Using PowerShell
Start-Service thirty-bees
Stop-Service thirty-bees
Restart-Service thirty-bees

# Check status
Get-Service thirty-bees
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream thirty_bees_backend {
    server 127.0.0.1:80;
}

server {
    listen 80;
    server_name thirty_bees.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name thirty_bees.example.com;

    ssl_certificate /etc/ssl/certs/thirty_bees.example.com.crt;
    ssl_certificate_key /etc/ssl/private/thirty_bees.example.com.key;

    location / {
        proxy_pass http://thirty_bees_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName thirty_bees.example.com
    Redirect permanent / https://thirty_bees.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName thirty_bees.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/thirty_bees.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/thirty_bees.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:80/
    ProxyPassReverse / http://127.0.0.1:80/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend thirty_bees_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/thirty_bees.pem
    redirect scheme https if !{ ssl_fc }
    default_backend thirty_bees_backend

backend thirty_bees_backend
    balance roundrobin
    server thirty_bees1 127.0.0.1:80 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R thirty_bees:thirty_bees /etc/thirty_bees
sudo chmod 750 /etc/thirty_bees

# Configure firewall
sudo firewall-cmd --permanent --add-port=80/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status thirty-bees

# View logs
sudo journalctl -u thirty-bees -f

# Monitor resource usage
top -p $(pgrep thirty_bees)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/thirty_bees"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/thirty_bees-backup-$DATE.tar.gz" /etc/thirty_bees /var/lib/thirty_bees

echo "Backup completed: $BACKUP_DIR/thirty_bees-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop thirty-bees

# Restore from backup
tar -xzf /backup/thirty_bees/thirty_bees-backup-*.tar.gz -C /

# Start service
sudo systemctl start thirty-bees
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u thirty-bees -n 100
sudo tail -f /var/log/thirty_bees/thirty_bees.log

# Check configuration
thirty-bees --version

# Check permissions
ls -la /etc/thirty_bees
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 80

# Test connectivity
telnet localhost 80

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep thirty_bees)

# Check disk I/O
iotop -p $(pgrep thirty_bees)

# Check connections
ss -an | grep 80
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  thirty_bees:
    image: thirty_bees:latest
    ports:
      - "80:80"
    volumes:
      - ./config:/etc/thirty_bees
      - ./data:/var/lib/thirty_bees
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update thirty_bees

# Debian/Ubuntu
sudo apt update && sudo apt upgrade thirty_bees

# Arch Linux
sudo pacman -Syu thirty_bees

# Alpine Linux
apk update && apk upgrade thirty_bees

# openSUSE
sudo zypper update thirty_bees

# FreeBSD
pkg update && pkg upgrade thirty_bees

# Always backup before updates
tar -czf /backup/thirty_bees-pre-update-$(date +%Y%m%d).tar.gz /etc/thirty_bees

# Restart after updates
sudo systemctl restart thirty-bees
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/thirty_bees

# Clean old logs
find /var/log/thirty_bees -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/thirty_bees
```

## Additional Resources

- Official Documentation: https://docs.thirty_bees.org/
- GitHub Repository: https://github.com/thirty_bees/thirty_bees
- Community Forum: https://forum.thirty_bees.org/
- Best Practices Guide: https://docs.thirty_bees.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
