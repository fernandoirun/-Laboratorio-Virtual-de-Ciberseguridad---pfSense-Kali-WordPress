**[Read in English](README.md)**

# Laboratorio de ciberseguridad

Una red virtual pequeña para practicar sin tocar la de nadie: un cortafuegos, la máquina de un atacante y un servidor web al que apuntar. Montada en VirtualBox, como trabajo de clase de ASIR, en enero de 2026. El trabajo es el montaje: no hay ataques documentados.

<picture>
  <source media="(min-width: 601px) and (prefers-color-scheme: dark)" srcset="images/homelab-es-dark.png">
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="images/homelab-es-dark-mobile.png">
  <source media="(max-width: 600px)" srcset="images/homelab-es-light-mobile.png">
  <img src="images/homelab-es-light.png" alt="pfSense está entre internet, al que sale por el NAT de VirtualBox, y una red interna aislada llamada LAB-INT, 192.168.1.0/24, con dos máquinas: Kali Linux y un servidor web Ubuntu con Apache, PHP, MariaDB y WordPress.">
</picture>

**[El trabajo tal como lo entregué, con una captura de cada paso (PDF)](montajelaboratorio-fernandoirun.pdf)**

## Las piezas

- **pfSense**, `192.168.1.1/24`. Cortafuegos, puerta de enlace y DHCP. WAN en `em0`, LAN en `em1`.
- **Kali Linux**, `.100` por DHCP. El atacante que ya está dentro.
- **Ubuntu 24.04**, `.101` por DHCP. Apache, PHP 8.3, MariaDB 10.11 y WordPress.

El DHCP reparte de la `.100` a la `.200`. pfSense deja salir a la LAN y no deja entrar nada, y la red interna no tiene otra forma de llegar al exterior.

## ¿Está bien la red? Capa por capa

Desde Kali, en este orden. La primera que falle dice dónde mirar:

```bash
ip a                       # ¿me ha dado dirección el DHCP?
ping -c 2 192.168.1.1      # ¿llego al cortafuegos?
ping -c 2 1.1.1.1          # ¿salgo a través de él?
ping -c 2 google.com       # ¿se resuelven los nombres?
```

## El servidor web

```bash
apt update && apt upgrade -y
apt install apache2 php libapache2-mod-php php-mysql -y
apt install mariadb-server mariadb-client -y
```

WordPress tiene su propio usuario en la base de datos, que puede tocar esa y ninguna otra:

```sql
CREATE DATABASE wordpress DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY '…';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
```

Y su propio sitio en Apache:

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

La última comprobación se hace desde Kali: el instalador de WordPress se abre en `http://192.168.1.101/wordpress`.

## Lo que falló

El primer `CREATE DATABASE` dio `ERROR 1115: Unknown character set: 'utf8_unicode_ci'`. Había escrito una intercalación donde va el juego de caracteres. El arreglo es la línea de arriba, con cada cosa en su sitio y `utf8mb4`, que admite todos los caracteres.

## Qué cambiaría hoy

- **Apagar el sitio por defecto de Apache.** El instalador se abre en `/wordpress`, y eso quiere decir que contesta el sitio por defecto y no el mío: sin `ServerName`, Apache usa el primero que carga. Con `a2dissite 000-default`, WordPress quedaría en `/`, en su propio sitio.
- **Darle al servidor web su propia red.** Kali y Ubuntu comparten tramo, así que lo que se dicen nunca pasa por pfSense: el cortafuegos ni ve el ataque ni puede pararlo. Se arregla con una tercera interfaz (una DMZ) y una regla para el puerto 80 y nada más.
- **Que el servidor web no pueda escribir en el código.** Le di la carpeta entera a `www-data`, así que un fallo en un complemento podría reescribir el propio WordPress. Solo hace falta poder escribir en `wp-content/uploads`.
- **HTTPS**, también aquí dentro. Las contraseñas cruzan esta red a la vista.

Las contraseñas del PDF solo existieron dentro de este laboratorio, y la de la base de datos es débil a propósito.
