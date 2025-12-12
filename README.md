📋 CARA PENGGUNAAN:
1. Upload ke GitHub:
bash

1. Buka GitHub repository Anda: https://github.com/sukronwae85-design/sshvmess-udp-costume
2. Klik "Add file" → "Create new file"
3. Nama file: vpn-panel.sh
4. Copy seluruh script di atas dan paste
5. Commit changes

2. AUTO INSTALL DI VPS (One Command):
bash

# SALIN DAN PASTE INI DI VPS ANDA:
curl -sSL https://raw.githubusercontent.com/sukronwae85-design/sshvmess-udp-costume/main/vpn-panel.sh | bash

3. Atau dengan wget:
bash

wget -q -O vpn.sh https://raw.githubusercontent.com/sukronwae85-design/sshvmess-udp-costume/main/vpn-panel.sh
chmod +x vpn.sh
./vpn.sh

4. Setelah instalasi, buka menu:
bash

menu
# atau
vpn-panel
# atau
./vpn-panel.sh menu

🎯 FITUR LENGKAP:
A. SSH + UDP Custom:

  ✅ Port 1-65535 TCP/UDP terbuka semua
  ✅ Support HTTP Injector format: IP:PORT@USER:PASS
    ✅ IP Limit per user (default 2 IP)
    ✅ Auto lock jika melanggar
    ✅ Limit bandwidth per user
    ✅ Expired date otomatis
B. Vmess + WebSocket:
    ✅ Port 443 dengan TLS
    ✅ Path: /vmess
    ✅ UUID otomatis generate
    ✅ QR Code generator
    ✅ IP Limit support

C. Backup System:

    ✅ Telegram Backup - Auto backup harian

    ✅ Email/Gmail Backup - Auto backup mingguan

    ✅ Manual backup anytime

    ✅ Restore from backup

    ✅ Backup logs monitoring

D. Domain & SSL:

    ✅ Auto setup Let's Encrypt SSL

    ✅ Domain pointing guide

    ✅ Auto SSL renewal

E. Monitoring:

    ✅ Server status real-time

    ✅ Bandwidth monitoring (vnstat)

    ✅ Port testing

    ✅ User statistics

    ✅ Service status

F. Management:

    ✅ Create/Delete/List users

    ✅ List users oneline

    ✅ Unlock locked users

    ✅ Fix all services

    ✅ Auto cleanup expired users

G. Auto Maintenance:

    ✅ Auto update system

    ✅ Auto cleanup logs

    ✅ Cron jobs management

    ✅ Auto restart failed services

🔧 TECH STACK:

    SSH Server - OpenSSH with custom config

    Proxy - Nginx (TCP/UDP forwarding)

    Vmess - Xray Core

    Database - SQLite3

    Firewall - iptables (all ports open)

    SSL - Let's Encrypt/Certbot

    Monitoring - vnstat, systemd

📊 MENU OPTIONS:

    Create SSH User

    Create Vmess User

    List All Users (detail & oneline)

    Delete User

    Unlock User

    Setup Domain & SSL

    Backup System (Telegram/Email)

    Server Status & Monitoring

    Test All Ports

    Fix All Services

    Bandwidth Monitor

🚀 ONE COMMAND INSTALL:
bash

# Salin ini saja ke VPS Ubuntu 18/20/22 Anda:
curl -sSL https://raw.githubusercontent.com/sukronwae85-design/sshvmess-udp-costume/main/vpn-panel.sh | bash

Script ini sudah LENGKAP dan READY untuk GitHub Anda! 🎉
This response is AI-generated, for reference only.
 
