# Servicio SSH (Secure Shell)

| Servicio | Puerto / Protocolo | Regla Firewalld | Aseguramiento SELinux / Sistema |
| :--- | :--- | :--- | :--- |
| **SSH (`sshd`)** | `2222/TCP` (y `22/TCP` base) | `--add-port=2222/tcp` / `--add-service=ssh` | Puerto `2222/TCP` etiquetado como `ssh_port_t` |

---

## 01 Arquitectura y Requisitos
* **Sistema Operativo Servidor:** CentOS Stream (VirtualBox)[cite: 1]
* **Configuración de Red:** Adaptador Puente (*Bridge Adapter*) conectado a la interfaz activa del anfitrión (`enp0s3`).
* **Dirección IP del Servidor:** `192.168.100.145`[cite: 3]
* **Puerto de Escucha SSH:** `2222/TCP` (puerto personalizado)
* **Cliente Remoto:** Windows (MobaXterm Personal Edition v25.3) - IP `192.168.100.144`[cite: 3]

**Topología:**
`[Cliente Windows: 192.168.100.144]` <---> `(Red Local / Bridge)` <---> `[Servidor CentOS Stream: 192.168.100.145 : Puerto 2222/TCP]`

---

## 02 Despliegue y Configuración
Instalación del paquete `openssh-server`, configuración del puerto `2222` en `/etc/ssh/sshd_config` (`Port 2222`) y habilitación del demonio `sshd`:

```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo systemctl restart sshd
