# Cybersecurity home lab

An isolated virtual lab with a firewall, an attacker machine and a target web server, built from scratch in VirtualBox. I made it as coursework for my systems administration degree (ASIR).

**[Read the full write-up (PDF, in Spanish)](montajelaboratorio-fernandoirun.pdf)**

```
 Internet
    │ NAT (WAN)
 ┌──▼───────┐
 │ pfSense  │  firewall, DHCP, gateway
 └──┬───────┘
    │ LAB-INT (isolated internal network)
    ├───────────────┐
 ┌──▼───────┐  ┌────▼──────────────────────┐
 │ Kali     │  │ Ubuntu                    │
 │ Linux    │  │ Apache · PHP · MariaDB ·  │
 │          │  │ WordPress                 │
 └──────────┘  └───────────────────────────┘
```

## What the write-up covers

1. Virtual network design and isolation in VirtualBox.
2. pfSense: WAN and LAN interfaces, DHCP and default rules.
3. Kali Linux: connectivity checked layer by layer (gateway, Internet, DNS).
4. Ubuntu web server with Apache, PHP and MariaDB.
5. WordPress with a dedicated database user, file permissions and its own virtual host.
6. Final checks across the whole lab.

The credentials shown are weak on purpose and only ever existed inside this lab.

## En español

Laboratorio virtual aislado con cortafuegos (pfSense), máquina atacante (Kali Linux) y servidor web con WordPress, montado desde cero como trabajo de clase de ASIR. El documento explica cada paso: [montajelaboratorio-fernandoirun.pdf](montajelaboratorio-fernandoirun.pdf).
