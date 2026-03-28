# 🐧 Comandos Básicos de Proxmox VE (Guía de Consola)

¡Bienvenido a tu hoja de trucos para administrar Proxmox Virtual Environment (VE) directamente desde la terminal! Esta guía está diseñada para ser rápida, visual e intuitiva.

---

## 🔍 Información del Sistema

Antes de hacer cambios, siempre es bueno saber en qué versión estás y el estado de los servicios.

*   `pveversion -v`: Muestra la versión detallada de Proxmox y sus paquetes.
*   `systemctl status pveproxy`: Revisa el estado de la interfaz web (GUI) de Proxmox.
*   `systemctl restart pveproxy`: Reinicia la interfaz web si se queda colgada o inaccesible (¡no afecta a las VMs!).

---

## 🖥️ Gestión de Máquinas Virtuales (VMs)

El comando principal para VMs es `qm` (Qemu/KVM Virtual Machine Manager). Todo funciona con el **ID** de la máquina (ej: 100, 101, etc.).

| Comando | Descripción |
| :--- | :--- |
| `qm list` | 📋 Lista todas las VMs con su ID, nombre, estado (running/stopped) y memoria. |
| `qm start <ID>` | ▶️ Enciende una VM (ej. `qm start 100`). |
| `qm stop <ID>` | 🛑 Detiene una VM abruptamente (como desenchufarla). Usa con precaución. |
| `qm shutdown <ID>` | 📴 Apaga una VM de forma segura (como darle a "Apagar" en el SO). |
| `qm suspend <ID>` | ⏸️ Suspende/pausa una VM. |
| `qm resume <ID>` | ⏯️ Reanuda una VM suspendida. |
| `qm destroy <ID>` | 💀 Elimina completamente una VM y sus discos. ¡No hay vuelta atrás! |
| `qm clone <ID> <Nuevo_ID>`| 👯 Clona una VM a un nuevo ID (ej. `qm clone 100 102`). |
| `qm config <ID>` | ⚙️ Muestra la configuración actual de una VM. |

---

## 📦 Gestión de Contenedores LXC

Para contenedores (CTs), el comando estrella es `pct` (Proxmox Container Toolkit). Al igual que las VMs, se manejan por **ID**.

| Comando | Descripción |
| :--- | :--- |
| `pct list` | 📋 Lista todos los contenedores con su estado e información. |
| `pct start <ID>` | ▶️ Enciende un contenedor. |
| `pct stop <ID>` | 🛑 Detiene un contenedor. |
| `pct enter <ID>` | 🚪 Entra a la consola root del contenedor (¡Súper útil!). Sal con `exit`. |
| `pct exec <ID> <comando>`| ⚡ Ejecuta un comando dentro del CT sin entrar (ej. `pct exec 100 apt update`). |
| `pct destroy <ID>` | 💀 Elimina el contenedor. |
| `pct config <ID>` | ⚙️ Muestra la configuración de un contenedor. |

---

## 💾 Almacenamiento y Discos

Los comandos `pvesm` (Proxmox VE Storage Manager) te ayudan a ver dónde guardas tus cosas.

*   `pvesm status`: Muestra todos los almacenamientos configurados, su tipo y el espacio libre/usado.
*   `lsblk`: Lista todos los discos y particiones del sistema host (muy útil para añadir discos duros nuevos).

---

## 🌐 Redes y Conexiones

Si necesitas comprobar IPs o interfaces físicas en el servidor de Proxmox.

*   `ip a`: Muestra todas las interfaces de red y sus direcciones IP.
*   `cat /etc/network/interfaces`: Ve la configuración base de la red de Proxmox.

---

## 🔄 Actualizaciones del Sistema

Proxmox está basado en Debian, así que usa `apt` para actualizar.

*   `apt update`: Actualiza la lista de repositorios y paquetes disponibles.
*   `apt dist-upgrade`: Actualiza Proxmox a la última versión disponible (siempre usa este en lugar de *upgrade* normal).

> [!TIP]
> **Recuerda:** Siempre asegúrate de apuntar al **ID** correcto antes de ejecutar comandos destructivos (como `destroy` o `stop`). ¡Mide dos veces, corta una vez!
