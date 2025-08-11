# Complete Guide: Building VMTA (Virtual Mail Transfer Agent) on Ubuntu Server

## Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [System Preparation](#system-preparation)
4. [Installing Dependencies](#installing-dependencies)
5. [Postfix Installation and Configuration](#postfix-installation-and-configuration)
6. [Virtual Domains Setup](#virtual-domains-setup)
7. [Dovecot Configuration](#dovecot-configuration)
8. [Security Configuration](#security-configuration)
9. [Testing Your VMTA](#testing-your-vmta)
10. [Troubleshooting](#troubleshooting)
11. [Maintenance](#maintenance)

## Introduction

A Virtual Mail Transfer Agent (VMTA) is a mail server that handles multiple virtual domains and users on a single server instance. This guide will walk you through building a complete VMTA solution on Ubuntu Server using Postfix as the MTA and Dovecot for IMAP/POP3 services.

### What You'll Build
- **Postfix** - Mail Transfer Agent (SMTP server)
- **Dovecot** - IMAP/POP3 server for mail retrieval
- **Virtual domains** - Support for multiple email domains
- **SSL/TLS encryption** - Secure email transmission
- **Authentication** - User management and security

## Prerequisites

### Hardware Requirements
- **Minimum**: 1 CPU core, 1GB RAM, 20GB disk space
- **Recommended**: 2+ CPU cores, 2GB+ RAM, 50GB+ disk space

### Software Requirements
- Ubuntu Server 20.04 LTS or newer
- Root or sudo access
- Internet connection for package downloads
- Domain name(s) for email services

### Network Requirements
- Static IP address (recommended)
- Open ports: 25 (SMTP), 587 (submission), 993 (IMAPS), 995 (POP3S)
- DNS records configured (A, MX, PTR)

## System Preparation

### Step 1: Update Your System

First, ensure your Ubuntu Server is up to date:

```bash
# Update package lists
sudo apt update

# Upgrade existing packages
sudo apt upgrade -y

# Reboot if kernel was updated
sudo reboot
```

### Step 2: Set Hostname and Timezone

```bash
# Set hostname (replace 'mail' with your preferred hostname)
sudo hostnamectl set-hostname mail.yourdomain.com

# Set timezone
sudo timedatectl set-timezone your/timezone
# Example: sudo timedatectl set-timezone America/New_York

# Verify settings
hostnamectl
timedatectl
```

### Step 3: Configure Hosts File

```bash
# Edit hosts file
sudo nano /etc/hosts

# Add your server's IP and hostname
# Example:
# 192.168.1.100 mail.yourdomain.com mail
```

### Step 4: Install Essential Tools

```bash
# Install basic tools
sudo apt install -y \
    curl \
    wget \
    vim \
    htop \
    net-tools \
    ufw \
    certbot
```

## Installing Dependencies

### Step 5: Install Core Mail Components

```bash
# Install Postfix (Mail Transfer Agent)
sudo apt install -y postfix postfix-mysql

# Install Dovecot (IMAP/POP3 server)
sudo apt install -y \
    dovecot-core \
    dovecot-imapd \
    dovecot-pop3d \
    dovecot-lmtpd \
    dovecot-mysql

# Install additional utilities
sudo apt install -y \
    mailutils \
    swaks \
    telnet
```

### Step 6: Install Database (Optional)

For advanced setups with database-backed virtual users:

```bash
# Install MySQL/MariaDB
sudo apt install -y mariadb-server mariadb-client

# Secure MySQL installation
sudo mysql_secure_installation
```

## Postfix Installation and Configuration

### Step 7: Basic Postfix Configuration

During Postfix installation, you'll see configuration prompts:
1. **General type**: Select "Internet Site"
2. **System mail name**: Enter your domain (e.g., yourdomain.com)

### Step 8: Configure Postfix Main Settings

```bash
# Backup original configuration
sudo cp /etc/postfix/main.cf /etc/postfix/main.cf.backup

# Edit main configuration
sudo nano /etc/postfix/main.cf
```

Add/modify these settings in `/etc/postfix/main.cf`:

```conf
# Basic settings
myhostname = mail.yourdomain.com
mydomain = yourdomain.com
myorigin = $mydomain
inet_interfaces = all
inet_protocols = ipv4
mydestination = localhost

# Virtual domain settings
virtual_mailbox_domains = /etc/postfix/virtual_domains
virtual_mailbox_base = /var/mail/vhosts
virtual_mailbox_maps = hash:/etc/postfix/virtual_mailboxes
virtual_alias_maps = hash:/etc/postfix/virtual_aliases
virtual_uid_maps = static:5000
virtual_gid_maps = static:5000

# Security settings
smtpd_tls_cert_file = /etc/ssl/certs/ssl-cert-snakeoil.pem
smtpd_tls_key_file = /etc/ssl/private/ssl-cert-snakeoil.key
smtpd_use_tls = yes
smtpd_tls_auth_only = yes
smtp_tls_security_level = may

# SMTP restrictions
smtpd_recipient_restrictions = 
    permit_mynetworks,
    permit_sasl_authenticated,
    reject_unauth_destination

# Message size limit (25MB)
message_size_limit = 26214400
```

### Step 9: Configure Master Process

```bash
# Edit master configuration
sudo nano /etc/postfix/master.cf
```

Ensure these lines are uncommented and configured:

```conf
# SMTP service
smtp      inet  n       -       y       -       -       smtpd

# Submission service (port 587)
submission inet n       -       y       -       -       smtpd
  -o syslog_name=postfix/submission
  -o smtpd_tls_security_level=encrypt
  -o smtpd_sasl_auth_enable=yes
  -o smtpd_tls_auth_only=yes
```

## Virtual Domains Setup

### Step 10: Create Virtual Mail User

```bash
# Create virtual mail group and user
sudo groupadd -g 5000 vmail
sudo useradd -g vmail -u 5000 vmail -d /var/mail -s /sbin/nologin

# Create mail directories
sudo mkdir -p /var/mail/vhosts
sudo chown -R vmail:vmail /var/mail
sudo chmod -R 755 /var/mail
```

### Step 11: Configure Virtual Domains

```bash
# Create virtual domains file
sudo nano /etc/postfix/virtual_domains
```

Add your domains (one per line):
```
yourdomain.com
anotherdomain.com
```

```bash
# Create virtual mailboxes file
sudo nano /etc/postfix/virtual_mailboxes
```

Add mailboxes for your users:
```
user1@yourdomain.com    yourdomain.com/user1/
user2@yourdomain.com    yourdomain.com/user2/
admin@anotherdomain.com anotherdomain.com/admin/
```

```bash
# Create virtual aliases file (optional)
sudo nano /etc/postfix/virtual_aliases
```

Add aliases if needed:
```
postmaster@yourdomain.com   user1@yourdomain.com
webmaster@yourdomain.com    user1@yourdomain.com
```

### Step 12: Generate Database Files

```bash
# Generate postfix database files
sudo postmap /etc/postfix/virtual_mailboxes
sudo postmap /etc/postfix/virtual_aliases

# Restart postfix
sudo systemctl restart postfix
sudo systemctl enable postfix
```

## Dovecot Configuration

### Step 13: Configure Dovecot Main Settings

```bash
# Backup original configuration
sudo cp /etc/dovecot/dovecot.conf /etc/dovecot/dovecot.conf.backup

# Edit main dovecot configuration
sudo nano /etc/dovecot/dovecot.conf
```

Add/modify these settings:

```conf
# Listen on all interfaces
listen = *, ::

# Enable protocols
protocols = imap pop3 lmtp

# Logging
log_path = /var/log/dovecot.log
info_log_path = /var/log/dovecot-info.log
debug_log_path = /var/log/dovecot-debug.log
```

### Step 14: Configure Mail Location

```bash
# Edit mail configuration
sudo nano /etc/dovecot/conf.d/10-mail.conf
```

Configure mail location:

```conf
# Mail location
mail_location = maildir:/var/mail/vhosts/%d/%n

# Mail user
mail_uid = vmail
mail_gid = vmail

# Create directories automatically
mail_privileged_group = vmail
```

### Step 15: Configure Authentication

```bash
# Edit authentication configuration
sudo nano /etc/dovecot/conf.d/10-auth.conf
```

Configure authentication:

```conf
# Disable plaintext authentication
disable_plaintext_auth = yes

# Authentication mechanisms
auth_mechanisms = plain login

# Include auth configuration
!include auth-passwdfile.conf.ext
```

### Step 16: Configure Password File Authentication

```bash
# Edit password file auth configuration
sudo nano /etc/dovecot/conf.d/auth-passwdfile.conf.ext
```

Configure file-based authentication:

```conf
passdb {
  driver = passwd-file
  args = scheme=CRYPT username_format=%u /etc/dovecot/users
}

userdb {
  driver = passwd-file
  args = username_format=%u /etc/dovecot/users
}
```

### Step 17: Create User Database

```bash
# Create users file
sudo nano /etc/dovecot/users
```

Add users in the format: `user:password:uid:gid::/var/mail/vhosts/domain/user`

```
user1@yourdomain.com:{PLAIN}password123:5000:5000::/var/mail/vhosts/yourdomain.com/user1
user2@yourdomain.com:{PLAIN}password456:5000:5000::/var/mail/vhosts/yourdomain.com/user2
```

**Note**: Use stronger password hashing in production!

```bash
# Set proper permissions
sudo chown root:dovecot /etc/dovecot/users
sudo chmod 640 /etc/dovecot/users
```

### Step 18: Configure SSL for Dovecot

```bash
# Edit SSL configuration
sudo nano /etc/dovecot/conf.d/10-ssl.conf
```

Configure SSL settings:

```conf
# SSL enabled
ssl = yes

# SSL certificates
ssl_cert = </etc/ssl/certs/ssl-cert-snakeoil.pem
ssl_key = </etc/ssl/private/ssl-cert-snakeoil.key

# SSL protocols
ssl_protocols = !SSLv2 !SSLv3

# SSL ciphers
ssl_cipher_list = ALL:!LOW:!SSLv2:!EXP:!aNULL
```

### Step 19: Start Dovecot

```bash
# Start and enable dovecot
sudo systemctl restart dovecot
sudo systemctl enable dovecot

# Check status
sudo systemctl status dovecot
```

## Security Configuration

### Step 20: Configure Firewall

```bash
# Enable UFW firewall
sudo ufw enable

# Allow SSH
sudo ufw allow ssh

# Allow mail ports
sudo ufw allow 25/tcp    # SMTP
sudo ufw allow 587/tcp   # Submission
sudo ufw allow 993/tcp   # IMAPS
sudo ufw allow 995/tcp   # POP3S

# Check status
sudo ufw status
```

### Step 21: Obtain SSL Certificates (Let's Encrypt)

```bash
# Install certbot
sudo apt install -y certbot

# Obtain certificate
sudo certbot certonly --standalone -d mail.yourdomain.com

# Update Postfix to use Let's Encrypt certificates
sudo nano /etc/postfix/main.cf
```

Update SSL certificate paths in `/etc/postfix/main.cf`:

```conf
smtpd_tls_cert_file = /etc/letsencrypt/live/mail.yourdomain.com/fullchain.pem
smtpd_tls_key_file = /etc/letsencrypt/live/mail.yourdomain.com/privkey.pem
```

Update Dovecot SSL configuration in `/etc/dovecot/conf.d/10-ssl.conf`:

```conf
ssl_cert = </etc/letsencrypt/live/mail.yourdomain.com/fullchain.pem
ssl_key = </etc/letsencrypt/live/mail.yourdomain.com/privkey.pem
```

```bash
# Restart services
sudo systemctl restart postfix
sudo systemctl restart dovecot
```

### Step 22: Set Up Certificate Auto-Renewal

```bash
# Create renewal hook
sudo nano /etc/letsencrypt/renewal-hooks/deploy/restart-mail.sh
```

Add renewal script:

```bash
#!/bin/bash
systemctl restart postfix
systemctl restart dovecot
```

```bash
# Make executable
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/restart-mail.sh

# Test renewal
sudo certbot renew --dry-run
```

## Testing Your VMTA

### Step 23: Test SMTP (Sending Mail)

```bash
# Test with swaks
swaks --to user1@yourdomain.com \
      --from test@external.com \
      --server localhost \
      --port 25

# Test authenticated submission
swaks --to external@gmail.com \
      --from user1@yourdomain.com \
      --server localhost \
      --port 587 \
      --auth \
      --auth-user user1@yourdomain.com \
      --auth-password password123 \
      --tls
```

### Step 24: Test IMAP (Receiving Mail)

```bash
# Test IMAP connection
telnet localhost 993

# Or test with openssl for SSL
openssl s_client -connect localhost:993 -crlf
```

IMAP test commands:
```
a001 LOGIN user1@yourdomain.com password123
a002 LIST "" "*"
a003 SELECT INBOX
a004 LOGOUT
```

### Step 25: Test POP3

```bash
# Test POP3 connection
openssl s_client -connect localhost:995 -crlf
```

POP3 test commands:
```
USER user1@yourdomain.com
PASS password123
LIST
QUIT
```

### Step 26: Check Logs

```bash
# Check Postfix logs
sudo tail -f /var/log/mail.log

# Check Dovecot logs
sudo tail -f /var/log/dovecot.log

# Check system logs
sudo journalctl -u postfix -f
sudo journalctl -u dovecot -f
```

## Troubleshooting

### Common Issues and Solutions

#### 1. "Connection Refused" Errors

**Problem**: Cannot connect to mail services

**Solutions**:
```bash
# Check if services are running
sudo systemctl status postfix
sudo systemctl status dovecot

# Check listening ports
sudo netstat -tlnp | grep -E ':25|:587|:993|:995'

# Check firewall
sudo ufw status
```

#### 2. Authentication Failures

**Problem**: Users cannot authenticate

**Solutions**:
```bash
# Check user database
sudo cat /etc/dovecot/users

# Test authentication manually
doveadm auth test user1@yourdomain.com password123

# Check dovecot auth logs
sudo grep auth /var/log/dovecot.log
```

#### 3. Mail Not Being Delivered

**Problem**: Emails are not reaching mailboxes

**Solutions**:
```bash
# Check postfix queue
sudo postqueue -p

# Check mailbox permissions
sudo ls -la /var/mail/vhosts/yourdomain.com/

# Fix permissions if needed
sudo chown -R vmail:vmail /var/mail/vhosts/
```

#### 4. SSL Certificate Issues

**Problem**: SSL/TLS connection errors

**Solutions**:
```bash
# Check certificate validity
sudo openssl x509 -in /etc/letsencrypt/live/mail.yourdomain.com/cert.pem -text -noout

# Test SSL connection
openssl s_client -connect mail.yourdomain.com:993

# Renew certificate if expired
sudo certbot renew
```

#### 5. DNS Issues

**Problem**: Mail not routing properly

**Solutions**:
```bash
# Check MX records
dig MX yourdomain.com

# Check A record
dig A mail.yourdomain.com

# Check reverse DNS
dig -x YOUR_SERVER_IP
```

## Maintenance

### Regular Maintenance Tasks

#### Daily Tasks
```bash
# Check logs for errors
sudo grep -i error /var/log/mail.log | tail -20

# Check disk space
df -h /var/mail

# Check service status
sudo systemctl status postfix dovecot
```

#### Weekly Tasks
```bash
# Clean old logs
sudo logrotate -f /etc/logrotate.d/rsyslog

# Update system packages
sudo apt update && sudo apt upgrade

# Check certificate expiration
sudo certbot certificates
```

#### Monthly Tasks
```bash
# Backup configuration files
sudo tar -czf /backup/mail-config-$(date +%Y%m%d).tar.gz \
    /etc/postfix/ \
    /etc/dovecot/ \
    /var/mail/vhosts/

# Review security logs
sudo grep -i "authentication failure" /var/log/auth.log

# Clean mail queue if needed
sudo postsuper -d ALL deferred
```

### Performance Monitoring

```bash
# Monitor mail queue
watch 'postqueue -p | tail -1'

# Monitor connections
sudo netstat -an | grep -E ':25|:587|:993|:995' | wc -l

# Monitor disk usage
du -sh /var/mail/vhosts/*

# Monitor memory usage
free -h
ps aux | grep -E 'postfix|dovecot'
```

## Conclusion

You now have a fully functional VMTA running on Ubuntu Server! This setup includes:

- ✅ Postfix SMTP server for sending/receiving emails
- ✅ Dovecot IMAP/POP3 server for mail access
- ✅ Virtual domain support
- ✅ SSL/TLS encryption
- ✅ Basic security configuration
- ✅ Monitoring and maintenance procedures

### Next Steps

1. **Enhanced Security**: Implement SPF, DKIM, and DMARC records
2. **Spam Protection**: Install and configure SpamAssassin
3. **Webmail**: Set up Roundcube or SquirrelMail
4. **Monitoring**: Implement monitoring with tools like Nagios or Zabbix
5. **Backup**: Set up automated backups of mail data and configurations

### Important Security Notes

- Change default passwords immediately
- Regularly update your system and mail software
- Monitor logs for suspicious activity
- Implement fail2ban for brute force protection
- Consider using database backends for larger installations

Remember to customize configurations according to your specific requirements and security policies!