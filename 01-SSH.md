# Servicio SSH (Secure Shell)

| Servicio | Puerto / Protocolo | Regla Firewalld | Aseguramiento SELinux / Sistema |
| :--- | :--- | :--- | :--- |
| **SSH (`sshd`)** | `22/TCP` | `--add-service=ssh` | Puerto etiquetado `ssh_port_t` |

---

## 01 Arquitectura y Requisitos
* **Sistema Operativo Servidor:** CentOS Stream (VirtualBox)
* **Configuración de Red:** Adaptador Puente (*Bridge Adapter*) conectado a la interfaz activa del anfitrión (`enp0s3`).
* **Dirección IP del Servidor:** `192.168.100.145`
* **Cliente Remoto:** Windows (MobaXterm Personal Edition v25.3) - IP `192.168.100.144`

**Topología:**
`[Cliente Windows: 192.168.100.144]` <---> `(Red Local / Bridge)` <---> `[Servidor CentOS Stream: 192.168.100.145 : Puerto 22/TCP]`

---

## 02 Despliegue y Configuración
Instalación del paquete `openssh-server` y habilitación del demonio `sshd` en el arranque del sistema:

```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd