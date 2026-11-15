
<img width="975" height="592" alt="FIGURA1" src="https://github.com/user-attachments/assets/dd3f637c-1232-4fd0-af25-39a51f534528" />
# Servicio SSH (Secure Shell)

| Servicio | Puerto / Protocolo | Regla Firewalld | Aseguramiento SELinux / Sistema |
| :--- | :--- | :--- | :--- |
| **SSH (`sshd`)** | `2222/TCP` (y `22/TCP` base) | `--add-port=2222/tcp` / `--add-service=ssh` | Puerto `2222/TCP` etiquetado como `ssh_port_t` |

---

## 01 Arquitectura y Requisitos
* **Sistema Operativo Servidor:** CentOS Stream (VirtualBox)
* **Configuración de Red:** Adaptador Puente (*Bridge Adapter*) conectado a la interfaz activa (`enp0s3`).
* **Dirección IP del Servidor:** `192.168.100.145`
* **Puerto de Escucha SSH:** `2222/TCP`
* **Cliente Remoto:** Windows (MobaXterm Personal Edition v25.3) - IP `192.168.100.144`

**Topología:**
`[Cliente Windows: 192.168.100.144]` <---> `(Red Local / Bridge)` <---> `[Servidor CentOS Stream: 192.168.100.145 : Puerto 2222/TCP]`

---

## 02 Despliegue y Configuración
Instalación del paquete `openssh-server`, ajuste del puerto `2222` en `/etc/ssh/sshd_config` (`Port 2222`) y habilitación del demonio `sshd`:

```bash
sudo dnf install -y openssh-server
sudo systemctl enable --now sshd
sudo systemctl restart sshd
---

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Puerto abierto:** `2222/TCP` (endurecimiento por cambio de puerto por defecto).
* **Reglas de Firewalld aplicadas:**

```bash
sudo firewall-cmd --add-port=2222/tcp --permanent
sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all