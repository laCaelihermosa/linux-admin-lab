# Proyecto 01 - Ubuntu Server

Fecha: 10-Jun-2026

## Objetivo

Desplegar una máquina virtual Ubuntu Server 26.04 LTS funcional utilizando VirtualBox, validando conectividad de red, acceso administrativo y operación básica del sistema.

## Arquitectura

Windows 11
│
└── VirtualBox
     │
     └── Ubuntu Server 26.04 LTS

## Tecnologías utilizadas

- Ubuntu Server 26.04 LTS
- Oracle VirtualBox
- Linux CLI
- ICMP (ping)
- TCP/IP

## Validaciones realizadas

### Conectividad a Internet

Comando:

ping -c 4 google.com

Resultado:

- Resolución DNS exitosa
- Conectividad IPv4 funcional
- 0% packet loss

### Identidad del usuario

Comando:

whoami

Resultado:

- Usuario administrador creado correctamente

### Directorio Home

Comando:

pwd

Resultado:

- Directorio personal configurado correctamente

## Comandos básicos de diagnóstico Linux

| Qué revisar    | Comando               |
| -------------- | --------------------- |
| Usuario actual | `whoami`              |
| Hostname       | `hostnamectl`         |
| IP             | `ip a`                |
| Rutas          | `ip route`            |
| Internet       | `ping 8.8.8.8`        |
| DNS            | `ping google.com`     |
| Kernel         | `uname -r`            |
| Sistema        | `cat /etc/os-release` |
| Grupos         | `id`                  |
| Servicios      | `systemctl`           |
| Disco          | `df -h`               |
| Memoria        | `free -h`             |
| Procesos       | `top`                 |

## Evidencia de despliegue
<p align="center">
  <img src="image.png" alt="Ubuntu Server funcionando">
</p>
