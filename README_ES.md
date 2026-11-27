# USBAnywhere — Archivo Oficial de Distribución y Espejo

[![Ko-fi](https://img.shields.io/badge/Ko--fi-Apoyar%20Proyecto-FF5E5B?style=flat-square&logo=ko-fi&logoColor=white)](https://ko-fi.com/oscarlosu)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg?style=flat-square)](https://www.gnu.org/licenses/gpl-3.0)

**[🇬🇧 English](README.md) · [🇪🇸 Español](README_ES.md)**

Este repositorio sirve como espejo de respaldo centralizado y archivo de distribución para las versiones del ecosistema de código abierto **USBAnywhere**.

Las versiones oficiales, el código fuente, el seguimiento de incidencias y las discusiones técnicas se alojan en sus repositorios principales:

- **Cliente Windows y Linux**: [oscarlosu-lab/USBAnywhere](https://github.com/oscarlosu-lab/USBAnywhere)
- **Servidor Windows, macOS y Linux**: [oscarlosu-lab/USBAnywhere-Server](https://github.com/oscarlosu-lab/USBAnywhere-Server)
- **Android y Android TV**: [oscarlosu-lab/USBAnywhere-Android](https://github.com/oscarlosu-lab/USBAnywhere-Android)
- **Portal Web y Documentación**: [oscarlosu-lab.github.io/USBAnywhere](https://oscarlosu-lab.github.io/USBAnywhere/)
- **Foro de la Comunidad**: [r/UsbAnywhere](https://www.reddit.com/r/UsbAnywhere/)

---

## Versiones Estables Actuales (Cliente v3.4.1 · Servidor v3.3.2 · Android v3.3.2)

### 1. USBAnywhere Client (Windows 10 / 11 y Linux)

**Versión 3.4.1** — [Página Principal de Release](https://github.com/oscarlosu-lab/USBAnywhere/releases/tag/v3.4.1) | [Release Espejo](https://github.com/oscarlosu-lab/USBAnywhere-Downloads/releases/tag/client-v3.4.1)

| Paquete | Arquitectura / SO | Formato | Enlace de Descarga |
|---|---|---|---|
| Instalador Windows | Windows 10/11 x64 | Setup EXE | [USBAnywhere_Setup_v3.4.1.exe](https://github.com/oscarlosu-lab/USBAnywhere/releases/download/v3.4.1/USBAnywhere_Setup_v3.4.1.exe) |
| Archivo Portable | Windows 10/11 x64 | ZIP | [USBAnywhere-v3.4.1-x64.zip](https://github.com/oscarlosu-lab/USBAnywhere/releases/download/v3.4.1/USBAnywhere-v3.4.1-x64.zip) |
| Archivo Portable | Windows 10/11 ARM64 | ZIP | [USBAnywhere-v3.4.1-arm64.zip](https://github.com/oscarlosu-lab/USBAnywhere/releases/download/v3.4.1/USBAnywhere-v3.4.1-arm64.zip) |
| Cliente y Servidor Universal Linux | Linux (`vhci_hcd` + `TCP 3241`) | Script Shell | [install-server.sh](https://github.com/oscarlosu-lab/USBAnywhere/blob/main/scripts/install-server.sh) |
| Sumas SHA-256 | Todos | TXT | [SHA256SUMS.txt](https://github.com/oscarlosu-lab/USBAnywhere/releases/download/v3.4.1/SHA256SUMS.txt) |

---

### 2. USBAnywhere Server (Windows 10 / 11)

**Versión 3.3.2** — [Página Principal de Release](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/tag/v3.3.2) | [Release Espejo](https://github.com/oscarlosu-lab/USBAnywhere-Downloads/releases/tag/server-v3.3.2)

| Paquete | Arquitectura | Formato | Enlace de Descarga |
|---|---|---|---|
| Instalador Windows | x64 | Setup EXE | [USBAnywhere-Server_Setup_v3.3.2.exe](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/download/v3.3.2/USBAnywhere-Server_Setup_v3.3.2.exe) |
| Archivo Portable | x64 | ZIP | [USBAnywhere-Server-v3.3.2-x64-Portable.zip](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/download/v3.3.2/USBAnywhere-Server-v3.3.2-x64-Portable.zip) |
| Sumas SHA-256 | Todos | TXT | [SHA256SUMS.txt](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/download/v3.3.2/SHA256SUMS.txt) |

---

### 3. USBAnywhere Android y Android TV

**Versión 3.3.2** — [Página Principal de Release](https://github.com/oscarlosu-lab/USBAnywhere-Android/releases/tag/v3.3.2)

| Paquete | Plataforma | Formato | Enlace de Descarga |
|---|---|---|---|
| Paquete Sideload Independiente | Android 8.0+ / Android TV / Shield | APK | [USBAnywhere-Android-v3.3.2.apk](https://github.com/oscarlosu-lab/USBAnywhere-Android/releases/download/v3.3.2/USBAnywhere-Android-v3.3.2.apk) |

---

### 4. USBAnywhere Server para macOS (Apple Silicon M1..M4 e Intel)

**Versión 3.3.2** — [Página Principal de Release](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/tag/v3.3.2) | [Guía de Documentación](https://github.com/oscarlosu-lab/USBAnywhere-Server/blob/main/docs/USAGE_MACOS_ES.md)

| Paquete | Plataforma | Formato | Descarga / Instalación |
|---|---|---|---|
| Instalación Automática en 1 Clic | macOS 13+ (Ventura, Sonoma, Sequoia) | Script Shell | `curl -fsSL https://raw.githubusercontent.com/oscarlosu-lab/USBAnywhere-Server/main/scripts/install-server-mac.sh \| sudo bash` |
| Binario Universal Nativo | macOS 13+ (Apple Silicon e Intel) | Binario | [usbanywhere-server-mac](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/download/v3.3.2/usbanywhere-server-mac) |
| Paquete Tarball | macOS 13+ (Universal) | TAR.GZ | [USBAnywhere-Server-macOS-v3.3.2.tar.gz](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/download/v3.3.2/USBAnywhere-Server-macOS-v3.3.2.tar.gz) |
| Archivo ZIP | macOS 13+ (Universal) | ZIP | [USBAnywhere-Server-macOS-v3.3.2.zip](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/download/v3.3.2/USBAnywhere-Server-macOS-v3.3.2.zip) |
| Sumas SHA-256 | macOS | TXT | [SHA256SUMS-macOS.txt](https://github.com/oscarlosu-lab/USBAnywhere-Server/releases/download/v3.3.2/SHA256SUMS-macOS.txt) |

---

## Verificación de Integridad

Para verificar la integridad de cualquier paquete descargado frente a su suma SHA-256 publicada:

### Windows (PowerShell)
```powershell
Get-FileHash .\USBAnywhere_Setup_v3.4.1.exe -Algorithm SHA256
```

### Linux / macOS
```bash
sha256sum -c SHA256SUMS.txt
```

---

## Firma de Código y Aviso de Seguridad

- **Paquetes de Windows**: los binarios e instaladores se compilan directamente desde los repositorios de código abierto mediante flujos automatizados. Los drivers kernel UDE (`usbip2_ude.sys`, `usbip2_filter.sys`) cuentan con certificación Microsoft WHQL y contrafirma de Microsoft Time-Stamp Service.
- **Paquetes de Android**: los APK se firman con el keystore de release del proyecto y admiten instalación directa en teléfonos, tablets y Android TV / Nvidia Shield.
- **Paquetes de macOS**: binarios universales nativos en Swift con puente IOKit, persistencia LaunchDaemon y soporte en la barra de menú.

---

## Licencia

Todos los componentes de software de la suite USBAnywhere se distribuyen bajo la licencia **GNU General Public License v3.0 (GPL-3.0)**.
