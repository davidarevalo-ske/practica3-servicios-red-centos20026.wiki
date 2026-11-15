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

Evidencia de instalación y activación:
(BORRA ESTA LÍNEA Y PEGA AQUÍ LA CAPTURA 1 DE SSH)

03 Aseguramiento Seguridad SELinux/Firewall
Puerto abierto: 2222/TCP (endurecimiento por cambio de puerto por defecto).

Reglas de Firewalld aplicadas:

Bash


sudo firewall-cmd --add-port=2222/tcp --permanent
sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
Política SELinux: Registro del puerto 2222/TCP bajo el tipo ssh_port_t (sudo semanage port -a -t ssh_port_t -p tcp 2222) para permitir que el demonio sshd (sshd_t) pueda enlazarlo.

04 Pruebas de Aceptación y Troubleshooting
Validación Operativa
Conexión remota exitosa desde MobaXterm hacia arevalo@192.168.100.145 por el puerto 2222:

(BORRA ESTA LÍNEA Y PEGA AQUÍ LA CAPTURA 2 DE SSH)

Troubleshooting (3 Incidentes Comunes)
Error Permission denied al reiniciar sshd tras cambiar al puerto 2222:

Causa: SELinux bloquea por defecto cualquier puerto diferente al 22 para el demonio SSH.

Solución: Etiquetar el puerto ejecutando sudo semanage port -a -t ssh_port_t -p tcp 2222 y reiniciar con sudo systemctl restart sshd.

Connection timed out al conectar desde MobaXterm:

Causa: El puerto 2222/TCP no está abierto en el cortafuegos o la VM está en modo NAT.

Solución: Cambiar la red a Adaptador Puente y abrir el puerto con sudo firewall-cmd --add-port=2222/tcp --permanent && sudo firewall-cmd --reload.

Connection refused desde el cliente:

Causa: En MobaXterm se dejó configurado el puerto 22 por defecto en lugar de especificar el puerto 2222.

Solución: Especificar el puerto 2222 en el campo Port de la sesión SSH en MobaXterm.