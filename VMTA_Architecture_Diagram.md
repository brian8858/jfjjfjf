# VMTA Architecture Diagram

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           VMTA (Virtual Mail Transfer Agent)                │
│                                Ubuntu Server                                │
└─────────────────────────────────────────────────────────────────────────────┘

## Network Flow Diagram

```
Internet/External Networks
           │
           ▼
    ┌─────────────┐
    │   Firewall  │ ◄─── UFW Configuration
    │ (Port Rules)│      - Port 25 (SMTP)
    └─────────────┘      - Port 587 (Submission)
           │              - Port 993 (IMAPS)
           ▼              - Port 995 (POP3S)
    ┌─────────────┐
    │ SSL/TLS     │ ◄─── Let's Encrypt Certificates
    │ Termination │      - Auto-renewal via certbot
    └─────────────┘
           │
           ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            VMTA Core Components                            │
├─────────────────────────────┬───────────────────────────────────────────────┤
│         POSTFIX             │              DOVECOT                          │
│    (Mail Transfer Agent)    │         (IMAP/POP3 Server)                   │
│                             │                                               │
│  ┌─────────────────────┐   │   ┌─────────────────────────────────────────┐ │
│  │   SMTP Service      │   │   │        IMAP Service                     │ │
│  │   (Port 25)         │   │   │        (Port 993)                       │ │
│  │                     │   │   │                                         │ │
│  │ • Receive emails    │   │   │  • Mail retrieval                       │ │
│  │ • Virtual domains   │   │   │  • Folder management                    │ │
│  │ • Anti-spam checks  │   │   │  • Message flags                        │ │
│  └─────────────────────┘   │   └─────────────────────────────────────────┘ │
│                             │                                               │
│  ┌─────────────────────┐   │   ┌─────────────────────────────────────────┐ │
│  │ Submission Service  │   │   │        POP3 Service                     │ │
│  │   (Port 587)        │   │   │        (Port 995)                       │ │
│  │                     │   │   │                                         │ │
│  │ • Authenticated     │   │   │  • Mail download                        │ │
│  │   sending           │   │   │  • Message deletion                     │ │
│  │ • SASL auth         │   │   │  • Simple retrieval                     │ │
│  └─────────────────────┘   │   └─────────────────────────────────────────┘ │
└─────────────────────────────┴───────────────────────────────────────────────┘
           │                               │
           ▼                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                        Authentication & Storage                             │
├─────────────────────────────┬───────────────────────────────────────────────┤
│      User Database          │           Mail Storage                        │
│                             │                                               │
│  ┌─────────────────────┐   │   ┌─────────────────────────────────────────┐ │
│  │  /etc/dovecot/users │   │   │     /var/mail/vhosts/                   │ │
│  │                     │   │   │                                         │ │
│  │ user@domain.com     │   │   │  domain1.com/                           │ │
│  │ :{PLAIN}password    │   │   │  ├── user1/                             │ │
│  │ :5000:5000          │   │   │  │   ├── Maildir/                       │ │
│  │                     │   │   │  │   │   ├── new/                        │ │
│  │ Virtual mailboxes:  │   │   │  │   │   ├── cur/                        │ │
│  │ /etc/postfix/       │   │   │  │   │   └── tmp/                        │ │
│  │ virtual_mailboxes   │   │   │  └── user2/                             │ │
│  └─────────────────────┘   │   │      └── Maildir/...                    │ │
│                             │   │                                         │ │
│  ┌─────────────────────┐   │   │  domain2.com/                           │ │
│  │ Virtual Domains     │   │   │  └── admin/                             │ │
│  │                     │   │   │      └── Maildir/...                    │ │
│  │ /etc/postfix/       │   │   └─────────────────────────────────────────┘ │
│  │ virtual_domains     │   │                                               │
│  │                     │   │   Owner: vmail:vmail (UID:GID 5000:5000)     │
│  │ domain1.com         │   │   Permissions: 755                            │
│  │ domain2.com         │   │                                               │
│  └─────────────────────┘   │                                               │
└─────────────────────────────┴───────────────────────────────────────────────┘
```

## Component Interaction Flow

```
Email Sending Process (Outbound):
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Email Client │───▶│ Postfix      │───▶│ Remote MTA   │───▶│ Destination  │
│ (Port 587)   │    │ (Submission) │    │ (Port 25)    │    │ Mailbox      │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
       │                     │
       │                     ▼
       │            ┌──────────────┐
       │            │ Virtual      │
       │            │ User Auth    │
       │            │ (/etc/dovecot│
       │            │ /users)      │
       │            └──────────────┘
       │
       ▼
┌──────────────┐
│ SASL         │
│ Authentication│
└──────────────┘

Email Receiving Process (Inbound):
┌──────────────┐    ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│ Remote MTA   │───▶│ Postfix      │───▶│ Local        │───▶│ Maildir      │
│ (Port 25)    │    │ (SMTP)       │    │ Delivery     │    │ Storage      │
└──────────────┘    └──────────────┘    └──────────────┘    └──────────────┘
                             │                                      │
                             ▼                                      │
                    ┌──────────────┐                               │
                    │ Virtual      │                               │
                    │ Domain Check │                               │
                    │ (/etc/postfix│                               │
                    │ /virtual_*)  │                               │
                    └──────────────┘                               │
                                                                   │
Email Retrieval Process:                                          │
┌──────────────┐    ┌──────────────┐    ┌──────────────┐         │
│ Email Client │───▶│ Dovecot      │───▶│ Maildir      │◄────────┘
│ (IMAP/POP3)  │    │ (IMAP/POP3)  │    │ Files        │
└──────────────┘    └──────────────┘    └──────────────┘
       │                     │
       │                     ▼
       │            ┌──────────────┐
       │            │ User Auth    │
       │            │ (/etc/dovecot│
       │            │ /users)      │
       │            └──────────────┘
       │
       ▼
┌──────────────┐
│ SSL/TLS      │
│ Encryption   │
└──────────────┘
```

## File Structure Overview

```
/
├── etc/
│   ├── postfix/
│   │   ├── main.cf              # Main Postfix configuration
│   │   ├── master.cf            # Postfix service definitions
│   │   ├── virtual_domains      # List of virtual domains
│   │   ├── virtual_mailboxes    # User to mailbox mapping
│   │   ├── virtual_mailboxes.db # Compiled mailbox database
│   │   ├── virtual_aliases      # Email aliases
│   │   └── virtual_aliases.db   # Compiled aliases database
│   │
│   ├── dovecot/
│   │   ├── dovecot.conf         # Main Dovecot configuration
│   │   ├── users                # Virtual user database
│   │   └── conf.d/
│   │       ├── 10-auth.conf     # Authentication settings
│   │       ├── 10-mail.conf     # Mail location settings
│   │       ├── 10-ssl.conf      # SSL/TLS configuration
│   │       └── auth-passwdfile.conf.ext
│   │
│   ├── letsencrypt/
│   │   └── live/
│   │       └── mail.yourdomain.com/
│   │           ├── fullchain.pem # SSL certificate
│   │           └── privkey.pem   # SSL private key
│   │
│   └── ssl/
│       ├── certs/               # System SSL certificates
│       └── private/             # System SSL private keys
│
├── var/
│   ├── mail/
│   │   └── vhosts/              # Virtual mail storage
│   │       ├── domain1.com/
│   │       │   ├── user1/
│   │       │   │   └── Maildir/
│   │       │   │       ├── new/ # New messages
│   │       │   │       ├── cur/ # Current messages
│   │       │   │       └── tmp/ # Temporary files
│   │       │   └── user2/
│   │       │       └── Maildir/
│   │       └── domain2.com/
│   │           └── admin/
│   │               └── Maildir/
│   │
│   └── log/
│       ├── mail.log             # Postfix logs
│       ├── dovecot.log          # Dovecot logs
│       └── auth.log             # Authentication logs
│
└── home/
    └── vmail/                   # Virtual mail user home
```

## Security Layer Diagram

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Security Layers                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                        Network Security                             │   │
│  │                                                                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │   │
│  │  │     UFW     │  │  fail2ban   │  │   iptables  │                 │   │
│  │  │  Firewall   │  │ (optional)  │  │   (system)  │                 │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                          │
│                                  ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                      Transport Security                             │   │
│  │                                                                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │   │
│  │  │   SSL/TLS   │  │ Let's       │  │  Perfect    │                 │   │
│  │  │ Encryption  │  │ Encrypt     │  │  Forward    │                 │   │
│  │  │             │  │ Certs       │  │  Secrecy    │                 │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                          │
│                                  ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                    Application Security                             │   │
│  │                                                                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │   │
│  │  │    SASL     │  │   Virtual   │  │   Access    │                 │   │
│  │  │ Auth (SMTP) │  │    User     │  │  Controls   │                 │   │
│  │  │             │  │  Database   │  │             │                 │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                  │                                          │
│                                  ▼                                          │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                       Data Security                                 │   │
│  │                                                                     │   │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                 │   │
│  │  │ Filesystem  │  │   Mail      │  │   User      │                 │   │
│  │  │ Permissions │  │ Directory   │  │ Isolation   │                 │   │
│  │  │ (vmail:vmail│  │  Isolation  │  │ (UID/GID)   │                 │   │
│  │  │ 5000:5000)  │  │             │  │             │                 │   │
│  │  └─────────────┘  └─────────────┘  └─────────────┘                 │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Port Configuration Overview

```
┌─────────────┬─────────────┬─────────────┬─────────────────────────────────┐
│    Port     │   Protocol  │   Service   │           Purpose               │
├─────────────┼─────────────┼─────────────┼─────────────────────────────────┤
│     25      │    SMTP     │   Postfix   │ Mail receipt from other servers │
│    587      │  Submission │   Postfix   │ Authenticated mail submission   │
│    993      │   IMAPS     │   Dovecot   │ Secure IMAP (mail retrieval)    │
│    995      │   POP3S     │   Dovecot   │ Secure POP3 (mail download)     │
│     22      │    SSH      │   System    │ Remote administration           │
│     80      │    HTTP     │  (optional) │ Certificate validation          │
│    443      │   HTTPS     │  (optional) │ Web administration interface    │
└─────────────┴─────────────┴─────────────┴─────────────────────────────────┘

Flow Direction:
Inbound:  Internet → Port 25  → Postfix (SMTP)
Outbound: Postfix → Port 25   → Internet
Submit:   Clients → Port 587  → Postfix (Authenticated)
Retrieve: Clients → Port 993  → Dovecot (IMAPS)
Download: Clients → Port 995  → Dovecot (POP3S)
```

## DNS Requirements

```
Required DNS Records for mail.yourdomain.com:

┌─────────────┬─────────────────────────────────────────────────────────────┐
│ Record Type │                    Configuration                            │
├─────────────┼─────────────────────────────────────────────────────────────┤
│      A      │ mail.yourdomain.com  →  192.168.1.100                      │
│     MX      │ yourdomain.com       →  10 mail.yourdomain.com              │
│     PTR     │ 100.1.168.192.in-addr.arpa → mail.yourdomain.com           │
│     TXT     │ yourdomain.com       →  "v=spf1 mx ~all"                    │
│   CNAME     │ smtp.yourdomain.com  →  mail.yourdomain.com                 │
│   CNAME     │ imap.yourdomain.com  →  mail.yourdomain.com                 │
│   CNAME     │ pop3.yourdomain.com  →  mail.yourdomain.com                 │
└─────────────┴─────────────────────────────────────────────────────────────┘

Mail Flow:
sender@external.com
        │
        ▼
DNS MX Lookup: yourdomain.com → mail.yourdomain.com
        │
        ▼
DNS A Lookup: mail.yourdomain.com → 192.168.1.100
        │
        ▼
Connect to 192.168.1.100:25 (SMTP)
        │
        ▼
Deliver to recipient@yourdomain.com
```

This visual guide shows how all the VMTA components work together to provide a complete email service on Ubuntu Server. Each layer handles specific functions while maintaining security and reliability.