# Práctica 3: Servicios en Red (CentOS Stream)

* **Estudiante:** David Arévalo
* **Asignatura:** Sistemas Operativos I (Linux) - UCUENCA
* **Servidor:** CentOS Stream (`192.168.100.145`)

## Índice del Runbook

| Archivo / Pestaña | Servicio | Puerto / Protocolo |
| :--- | :--- | :--- |
| [[01-SSH]] | Servicio SSH (`sshd`) | `22/TCP` |
| [[02-NTP]] | Sincronización Horaria NTP (`chronyd`) | `123/UDP` |
| [[03-FTP]] | Servidor FTP Restringido (`vsftpd`) | `21/TCP` y `40000-40100/TCP` |
| [[04-HTTP]] | Servidor Web Apache (`httpd`) | `80/TCP` |