**[Leer en español](README.es.md)**

# Cybersecurity home lab

A small virtual network to practise on without touching anybody's: a firewall, an attacker's machine and a web server to aim at. Put together in VirtualBox, as coursework for my systems administration degree (ASIR), in January 2026. The work is the build itself: no attacks are documented.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="images/homelab-en-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/homelab-en-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="images/homelab-en-light-mobile.png">
  <img src="images/homelab-en-light.png" alt="pfSense sits between the internet, reached through VirtualBox NAT, and an isolated internal network called LAB-INT, 192.168.1.0/24, with two machines: Kali Linux and an Ubuntu web server with Apache, PHP, MariaDB and WordPress.">
</picture>

**[The write-up as I handed it in, with a screenshot of every step (PDF, in Spanish)](montajelaboratorio-fernandoirun.pdf)**

## The pieces

- **pfSense**, `192.168.1.1/24`. Firewall, gateway and DHCP. WAN on `em0`, LAN on `em1`.
- **Kali Linux**, `.100` from DHCP. The attacker who is already inside.
- **Ubuntu 24.04**, `.101` from DHCP. Apache, PHP 8.3, MariaDB 10.11 and WordPress.

DHCP hands out from `.100` to `.200`. pfSense lets the LAN out and nothing in, and the internal network has no other way to the outside.

## Is the network right? One layer at a time

From Kali, in this order. The first one that fails says where to look:

```bash
ip a                       # did DHCP give me an address?
ping -c 2 192.168.1.1      # do I reach the firewall?
ping -c 2 1.1.1.1          # do I get out through it?
ping -c 2 google.com       # do names resolve?
```

## The web server

```bash
apt update && apt upgrade -y
apt install apache2 php libapache2-mod-php php-mysql -y
apt install mariadb-server mariadb-client -y
```

WordPress gets a database user of its own, which can touch that database and no other:

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY '…';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
```

And a site of its own in Apache:

```apache
<VirtualHost *:80>
        DocumentRoot /var/www/html/wordpress
        <Directory /var/www/html/wordpress>
                AllowOverride All
        </Directory>
        ErrorLog ${APACHE_LOG_DIR}/error.log
        CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

```bash
a2ensite wordpress && a2enmod rewrite && systemctl reload apache2
```

The last check is made from Kali: the WordPress installer opens at `http://192.168.1.101/wordpress`.

## What went wrong

The first `CREATE DATABASE` failed with `ERROR 1115: Unknown character set: 'utf8_unicode_ci'`. I had written a collation where the character set goes. The fix is the line above, with each one in its place, and `utf8mb4`, which holds every character.

## What I would change today

- **Turn off Apache's default site.** The installer opens at `/wordpress`, which means the default site is answering, not mine: with no `ServerName`, Apache uses the first one it loads. With `a2dissite 000-default`, WordPress would be at `/`, on its own site.
- **Give the web server its own network.** Kali and Ubuntu share a segment, so what they say to each other never crosses pfSense: the firewall cannot see the attack or stop it. A third interface (a DMZ), with a rule for port 80 and nothing else, fixes that.
- **Make the code read-only for the web server.** I gave the whole folder to `www-data`, so a hole in a plugin could rewrite WordPress itself. Only `wp-content/uploads` needs to be writable.
- **HTTPS**, even in here. Passwords cross this network in the clear.

The passwords in the PDF only ever existed inside this lab, and the database one is weak on purpose.
