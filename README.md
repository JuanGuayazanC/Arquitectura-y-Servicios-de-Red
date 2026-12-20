# Arquitectura y Servicios de Red (AYSR)

Agrupa los laboratorios del curso, de los dos semestres en que se cursó: 2025-2 y 2026-1.

Cada submódulo es un repositorio independiente con su propio historial de commits y README. Para saber cómo aprovechar este repositorio, ver [Cómo usar este repositorio](#cómo-usar-este-repositorio).

## Sobre la materia

**Arquitectura y Servicios de Red (AYSR)**  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios en Gestión y Arquitectura de Datos, Tecnología y Ciberseguridad  
Ingeniería de Sistemas · Escuela Colombiana de Ingeniería Julio Garavito

**Profesores (2025-2):** CLAUDIA PATRICIA SANTIAGO CELY y FABIÁN EDUARDO SIERRA SÁNCHEZ  
**Profesores (2026-1):** WILLIAM FERNANDO SÁNCHEZ PACHECO y FABIÁN EDUARDO SIERRA SÁNCHEZ  
**Mantenido por:** [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)

## Estructura del proyecto

```
📦 Arquitectura-y-Servicios-de-Red
 ┣ 📂 Laboratorios/
 ┃ ┣ 📂 2025-2/
 ┃ ┃ ┣ 🔗 Creacion-de-Instancia-EC2-en-AWS-AYSR                      # Laboratorio 2.1: Creación de una instancia EC2 en AWS
 ┃ ┃ ┣ 🔗 Servidor-DNS-BIND-en-Slackware-y-Solaris-AYSR              # Laboratorio 3: Servidor DNS con BIND en Slackware y Solaris
 ┃ ┃ ┣ 🔗 Servicios-de-Aplicacion-y-Cableado-Estructurado-AYSR       # Laboratorio 4: Protocolos de la capa de aplicación y capa física
 ┃ ┃ ┣ 🔗 Bases-de-Datos-en-Red-y-en-Azure-AYSR                      # Laboratorio 5: Bases de datos y protocolos de red
 ┃ ┃ ┣ 🔗 Routers-y-Hosts-Virtuales-en-Apache-y-Nginx-AYSR           # Laboratorio 6: Simulación de routers y servidores web
 ┃ ┃ ┣ 🔗 Diagnostico-de-Red-SNMP-y-Traceroute-AYSR                  # Laboratorio 7: Infraestructura básica y capa de red
 ┃ ┃ ┗ 🔗 VLANs-Enlace-Troncal-y-Router-WiFi-AYSR                    # Laboratorio 8: Capa de enlace de datos y capa de aplicación
 ┃ ┗ 📂 2026-1/
 ┃   ┣ 🔗 Plataforma-Base-Windows-Server-y-Android-AYSR              # Laboratorio 1: Plataforma base
 ┃   ┣ 🔗 Configuracion-de-SO-y-Shell-Scripting-AYSR                 # Laboratorio 2: Sistema operativo, shell y software de soporte de red
 ┃   ┣ 🔗 Plataforma-Base-y-Servidor-DNS-AYSR                        # Laboratorio 3: Servidor DNS con BIND en CentOS y Slackware
 ┃   ┣ 🔗 Capa-de-Aplicacion-y-Capa-Fisica-AYSR                      # Laboratorio 4: Protocolos de la capa de aplicación y capa física
 ┃   ┣ 🔗 Protocolos-de-Red-para-Bases-de-Datos-AYSR                 # Laboratorio 5: Protocolos de red y bases de datos
 ┃   ┣ 🔗 Servidores-Web-Nginx-y-Apache-AYSR                         # Laboratorio 6: Routers y servidores web Apache y Nginx
 ┃   ┣ 🔗 Infraestructura-Basica-y-Capa-de-Red-AYSR                  # Laboratorio 7: Infraestructura básica y capa de red
 ┃   ┗ 🔗 Capa-de-Enlace-y-Aplicacion-AYSR                           # Laboratorio 8: Capa de enlace de datos y capa de aplicación
 ┣ ⚙️ .gitmodules                                                  # Rutas y URL de los submódulos
 ┗ 📄 README.md                                                     # Este archivo
```

## Temas del curso

El curso recorre la arquitectura de las redes de computadores por capas, montando los servicios sobre máquinas virtuales, equipos Cisco y la nube:

- **Plataforma base:** virtualización y administración de CentOS, Slackware, Solaris, Windows Server y Android.
- **Sistema operativo y shell:** usuarios, grupos, logs y scripts de administración en Bash.
- **Capa de aplicación:** DNS con BIND, servidores web Apache y Nginx, correo, FTP y NTP.
- **Bases de datos en red:** PostgreSQL, SQL Server y bases de datos en Azure.
- **Capa de red:** comandos de diagnóstico, ICMP, SNMP y enrutamiento estático en routers Cisco.
- **Capa de enlace y capa física:** switches, VLANs, enlaces troncales, WiFi y cableado estructurado.
- **Nube:** instancias EC2 en AWS y monitoreo con Azure Application Insights.

## Cosas a tener en cuenta

- La materia se cursó dos veces; los laboratorios de cada semestre están en su carpeta y llevan el número de la guía: en 2025-2, con el grupo de laboratorio 5L, y en 2026-1, con el 6L.
- Los laboratorios se hicieron en pareja: en 2025-2 con Juan Eduardo Vera Acero y en 2026-1 con Andrés Camilo Vivas Baquero.
- Cada laboratorio es un informe en LaTeX con su clase IEEE, capturas y, si los hay, archivos de configuración, capturas de tráfico y simulaciones de Packet Tracer.
- En 2026-1, la carpeta `scripts/` de cada laboratorio guarda el código que aparece en el informe. Algunos scripts se transcribieron o se reconstruyeron después de la entrega; el README de cada laboratorio dice cuáles.

## Herramientas

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/latex/latex-original.svg" width="60" alt="Logo de LaTeX" title="LaTeX" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/bash/bash-original.svg" width="60" alt="Logo de Bash" title="Bash" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/centos/centos-original.svg" width="60" alt="Logo de CentOS" title="CentOS" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/slackware" width="60" alt="Logo de Slackware" title="Slackware" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/oracle/oracle-original.svg" width="60" alt="Logo de Oracle Solaris" title="Oracle Solaris" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/windows11/windows11-original.svg" width="60" alt="Logo de Windows Server" title="Windows Server" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/android/android-original.svg" width="60" alt="Logo de Android" title="Android" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/vmware" width="60" alt="Logo de VMware" title="VMware" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/cisco" width="60" alt="Logo de Cisco Packet Tracer" title="Cisco Packet Tracer" />&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/wireshark" width="60" alt="Logo de Wireshark" title="Wireshark" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/putty/putty-original.svg" width="60" alt="Logo de PuTTY" title="PuTTY" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/apache/apache-original.svg" width="60" alt="Logo de Apache" title="Apache" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/nginx/nginx-original.svg" width="60" alt="Logo de Nginx" title="Nginx" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="60" alt="Logo de PostgreSQL" title="PostgreSQL" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/microsoftsqlserver/microsoftsqlserver-original.svg" width="60" alt="Logo de SQL Server" title="SQL Server" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/amazonwebservices/amazonwebservices-original.svg" width="60" alt="Logo de AWS" title="AWS" />&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/azure/azure-original.svg" width="60" alt="Logo de Microsoft Azure" title="Microsoft Azure" />
</p>

- **LaTeX (IEEEtran):** los informes de todos los laboratorios.
- **Bash:** scripts de administración, de red y de arranque de servicios.
- **CentOS, Slackware y Oracle Solaris:** servidores DNS (BIND), web y de bases de datos.
- **Windows Server y Android:** plataforma base, DNS y SQL Server en Windows; Android como cliente.
- **VMware:** máquinas virtuales de la plataforma base.
- **Cisco Packet Tracer:** simulación de redes, routers, switches y VLANs.
- **Wireshark:** captura y análisis de tráfico.
- **PuTTY y Telnet:** conexión a los equipos y solicitudes HTTP manuales.
- **Apache y Nginx:** servidores web.
- **PostgreSQL y SQL Server:** motores de bases de datos en red.
- **AWS y Microsoft Azure:** instancias EC2, bases de datos SQL y monitoreo con Application Insights.
- **Samba, SNMP y WiFi Analyzer:** carpetas compartidas, monitoreo de equipos y revisión de redes inalámbricas (sin logo).

## Cómo usar este repositorio

Este repositorio no contiene código directamente: es una colección de repositorios independientes, uno por actividad, organizados por carpetas. Cada carpeta es un submódulo de git que apunta al repositorio real de esa actividad.

> [!TIP]
> En GitHub, al entrar a la carpeta de una actividad se abre su repositorio, con su propio README.

## Acceso y aportes

Si quieres ver las actividades o contribuir, [abre un issue](https://github.com/JuanGuayazanC/Arquitectura-y-Servicios-de-Red/issues/new) en este repositorio.

Explora, estudia y colabora. 🌱
