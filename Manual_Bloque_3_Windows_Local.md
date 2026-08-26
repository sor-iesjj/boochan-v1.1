# 🚀 Bloque 3 (Windows en local) — Infraestructura de Servidores Local sobre Hyper-V (Windows Server 2025 + AD DS nativo)

> **Módulo:** Sistemas Operativos en Red (SOR) · 2.º Curso SMR
> **Profesor:** Pedro Navarro Miralles · IES Jorge Juan (Alicante)
> **Correo:** p.navarromiralles2@edu.gva.es
> **Entorno:** Hyper-V (máquina virtual local, sin cuenta cloud) — hermana de Bloque 2 (Ubuntu en local) (VirtualBox/Ubuntu), adaptación local de Bloque 4 · Azure (Azure) y Bloque 4 · AWS (AWS)
> **RA cubiertos:** RA.01, RA.02, RA.03, RA.04, RA.05, RA.06
> **⏱️ Tiempo estimado total:** ~13-14 horas repartidas en 9 sesiones (ver desglose por fase más abajo)

---

## ¿Qué es este proyecto?

Bloque 3 (Windows en local) es un itinerario práctico de **8 fases + auditoría final** en el que el alumno construye, desde cero y **dentro de su propio ordenador** (sin cuenta cloud, sin coste, sin depender de la conexión del aula), una infraestructura profesional completa: un servidor **Windows Server 2025** con **Controlador de Dominio (AD DS nativo)**, **VPN WireGuard**, **cuotas de disco (FSRM)**, **permisos avanzados (NTFS + Access-Based Enumeration)** y un **cliente Windows 11** integrado en el dominio — todo ello ejecutado como máquinas virtuales dentro de **Hyper-V**, la tecnología de virtualización que ya trae integrada Windows.

Es la versión **100% Microsoft** del proyecto Boochan. La teoría, la estructura del itinerario y los conceptos son los mismos que en Bloque 2 (Ubuntu en local) (VirtualBox/Ubuntu), Bloque 4 · Azure (Azure) y Bloque 4 · AWS (AWS), pero aquí se sustituye Samba AD DC por el rol **AD DS nativo** de Windows Server, y VirtualBox por **Hyper-V**.

---

## Relación con Bloque 2 (Ubuntu en local) (VirtualBox/Ubuntu)

Bloque 3 (Windows en local) comparte con Bloque 2 (Ubuntu en local) el **mismo itinerario pedagógico completo**: mismo dominio Active Directory (`BOOCHANLAB` / `BOOCHANLAB.LOCAL`), misma VPN WireGuard, mismas cuotas de disco, mismos permisos avanzados con ocultación de carpetas, y el mismo cliente Windows 11 final integrado en el dominio. Un alumno que complete cualquiera de las dos versiones ha aprendido exactamente los mismos conceptos de administración de sistemas en red — solo cambia el fabricante y la implementación técnica de cada pieza.

La diferencia de fondo es que Bloque 2 (Ubuntu en local) usa **Samba AD DC sobre Ubuntu Server**, una reimplementación de código abierto de Active Directory que exige ensamblar manualmente piezas independientes (`samba-tool`, `winbind` como traductor SID↔UID/GID, Loop Devices para las cuotas, `setfacl` + Access Based Enumeration emulada en `smb.conf`). Bloque 3 (Windows en local) usa el **producto original de Microsoft**: el rol AD DS se promociona con un único cmdlet nativo (`Install-ADDSForest`), no hace falta ningún traductor de identidades porque usuarios, sistema de archivos y controlador de dominio hablan el mismo idioma (SID) de principio a fin, las cuotas se aplican directamente sobre NTFS con FSRM sin discos virtuales de por medio, y Access-Based Enumeration es una función nativa del recurso SMB en lugar de una imitación. Ninguna de las dos filosofías es "mejor" en abstracto: Samba es gratuito y corre sobre Linux; AD DS requiere licencia de Windows Server pero ofrece una experiencia mucho más asistida y con menos piezas artesanales que puedan fallar a medio camino.

También cambia el hipervisor: Bloque 2 (Ubuntu en local) usa **VirtualBox** (Red Solo Anfitrión, snapshots), mientras que Bloque 3 (Windows en local) usa **Hyper-V**, la virtualización que trae Windows 11 Pro/Enterprise/Education integrada de fábrica (conmutadores virtuales, checkpoints). El concepto — un hipervisor de tipo "hosted" repartiendo los recursos del propio portátil entre el host y las VMs — es idéntico en ambos casos.

## Relación con Bloque 4 · Azure (Azure) y Bloque 4 · AWS (AWS)

Frente a las versiones cloud, Bloque 3 (Windows en local) comparte con Bloque 2 (Ubuntu en local) la misma ventaja de fondo: **no hay proveedor, no hay factura, no hay cuenta que crear ni credencial que perder**. El alumno es "el superordenador": Hyper-V reparte la RAM y CPU de su propio portátil entre el host (Windows 11) y dos VMs (servidor Windows Server + cliente Windows 11), conectadas por un conmutador virtual interno aislado de la red del instituto. No hay Security Group ni NSG que abrir — el filtrado de tráfico se hace *dentro* del propio servidor con el Firewall de Windows Defender, como se ve en la Auditoría Final. Es la opción preferible cuando no hay presupuesto para una cuenta cloud por alumno, cuando la conexión del aula no es fiable, o como primer contacto con virtualización antes de dar el salto a la nube.

---

## ⚠️ Antes de empezar: requisitos del equipo del aula (LÉEME)

- **Windows 11 debe ser Pro, Enterprise o Education.** Hyper-V **no existe en Windows 11 Home** — si el equipo del aula tiene Home, la práctica no es viable en ese equipo. Avisa al profesor.
- **Permisos de administrador** del sistema operativo anfitrión, necesarios para activar la característica Hyper-V (provoca un reinicio del equipo).
- **Virtualización por hardware (VT-x en Intel, AMD-V en AMD) activada en la BIOS/UEFI.** En equipos de aula gestionados centralizadamente puede estar bloqueada — si Hyper-V no se activa o la VM no arranca, es la primera causa a descartar con el profesor.
- **RAM mínima recomendada:** 4096 MB (4 GB) para la VM `WindowsServer` desde el principio (Windows Server 2025 con Desktop Experience necesita más que Ubuntu Server desde el primer momento), más 4096 MB adicionales para la VM cliente `Cliente-Windows11` a partir de la Fase 8. En un portátil de aula de 8-16 GB totales, cierra el resto de aplicaciones del host antes de encender ambas VMs a la vez.
- **Disco libre:** al menos 64 GB para el disco VHDX de `WindowsServer` (expansión dinámica) + 40 GB para `Cliente-Windows11`.
- **ISOs necesarias:** Windows Server 2025 (ISO de evaluación, 180 días, Centro de evaluación de Microsoft) para la Fase 1, y Windows 11 para la Fase 8.

---

## 🗺️ Índice de fases

| Fase | Título | Concepto Hyper-V / Windows Server clave |
|------|--------|-------------------------------------|
| [1](Fases/Fase_1.md) | Infraestructura Virtual Local (Hyper-V) | Hipervisor "Tipo 2" de Windows, conmutadores virtuales (`Default Switch` + `vSwitch-BOOCHANLAB`), IP estática |
| [2](Fases/Fase_2.md) | Preparación Inicial del Servidor | Identidad de Windows Server (`Rename-Computer`), IP con `New-NetIPAddress`, Windows Update antes de instalar roles |
| [3](Fases/Fase_3.md) | Conectividad VPN (WireGuard para Windows) | Túnel cifrado sobre red ya aislada, Tunnel Service, restricción de RDP al túnel |
| [4](Fases/Fase_4.md) | Aprovisionamiento del Dominio (AD DS nativo) | `Install-ADDSForest`, NTDS, Kerberos, DNS integrado, sin script externo |
| [5](Fases/Fase_5.md) | Gestión de Identidades (Usuarios y Grupos) | `New-ADUser`/`New-ADGroup`, SID nativo sin traducción, OUs |
| [6](Fases/Fase_6.md) | Almacenamiento con Cuotas (FSRM) | File Server Resource Manager, cuota directa sobre NTFS, sin discos virtuales |
| [7](Fases/Fase_7.md) | Seguridad Avanzada (NTFS + ABE) | `icacls`, herencia `(OI)(CI)`, Access-Based Enumeration nativa de SMB |
| [8](Fases/Fase_8.md) | Integración del Cliente (Windows 11) | Segunda VM en `vSwitch-BOOCHANLAB`, `Add-Computer`, RSAT, mapeo de unidades |
| [Final](Fases/Auditoria_Final.md) | Auditoría Final y Hardening | Zero Trust con el Firewall de Windows Defender local (sin Security Group externo) |

### Resumen de cada fase

**[Fase 1 — Infraestructura Virtual Local (Hyper-V)](Fases/Fase_1.md):** se activa la característica Hyper-V (solo en Windows 11 Pro/Enterprise/Education), se crea el conmutador interno `vSwitch-BOOCHANLAB` (IP del host `10.10.10.1/24`, sin DHCP propio a diferencia de VirtualBox) y la VM `WindowsServer` (Generación 2, 4096 MB RAM, 2 vCPU, disco VHDX de 64 GB) con dos adaptadores de red — `Default Switch` para Internet y `vSwitch-BOOCHANLAB` para la red aislada — instalando Windows Server 2025 Standard (Desktop Experience) con IP estática `10.10.10.10`. Se fija el nombre del proyecto: `BOOCHANLAB` / `BOOCHANLAB.LOCAL`.

**[Fase 2 — Preparación Inicial del Servidor](Fases/Fase_2.md):** a diferencia de Ubuntu (donde había que purgar Samba preinstalado), Windows Server no trae nada que estorbar — el trabajo es dar identidad. Se renombra el equipo a `WindowsServer` (`Rename-Computer`), se fija la IP `10.10.10.10/24` con `New-NetIPAddress`, se prepara el DNS local a `127.0.0.1` (anticipando la Fase 4) y se parchea el sistema con Windows Update antes de instalar ningún rol crítico.

**[Fase 3 — Conectividad VPN (WireGuard para Windows)](Fases/Fase_3.md):** se instala WireGuard para Windows (con su propio Tunnel Service) aunque el conmutador interno ya esté aislado por diseño — el objetivo es pedagógico: aprender a construir y verificar un túnel VPN cifrado punto a punto, y al final restringir el Escritorio Remoto para que solo pase por el túnel (`10.20.20.0/24`).

**[Fase 4 — Aprovisionamiento del Dominio (AD DS nativo)](Fases/Fase_4.md):** un único cmdlet, `Install-ADDSForest`, sustituye por completo al script `provision_boochan.sh` de Bloque 2 (Ubuntu en local): instala la base de datos NTDS, configura Kerberos, activa el DNS integrado y el nivel funcional `Win2025`, sin script externo ni repositorio Git que clonar. Se provisiona el dominio `BOOCHANLAB.LOCAL` (NetBIOS `BOOCHANLAB`).

**[Fase 5 — Gestión de Identidades (Usuarios y Grupos)](Fases/Fase_5.md):** se crean las OUs `Departamentos`/`Policia`/`Bomberos`, los grupos de seguridad `Policia` y `Bomberos`, y los usuarios `user1` y `user2` con `New-ADUser`/`New-ADGroup`. La simplificación clave: no existe ningún paso equivalente a `winbind` — los usuarios de AD ya son objetos nativos del mismo ecosistema que NTFS, sin traducción de identidades.

**[Fase 6 — Almacenamiento con Cuotas (FSRM)](Fases/Fase_6.md):** se instala el rol **FSRM** y se aplican cuotas físicas de 5 GB directamente sobre dos carpetas NTFS reales (`C:\ShareData\Prueba1` y `C:\ShareData\Prueba3`) con `New-FsrmQuotaTemplate`/`New-FsrmQuota`, sin crear ningún disco virtual (Loop Device) como en Bloque 2 (Ubuntu en local) — ni riesgo de romper el arranque por un `fstab` mal escrito.

**[Fase 7 — Seguridad Avanzada (NTFS + ABE)](Fases/Fase_7.md):** se rompe la herencia de permisos de `Prueba3` con `icacls /inheritance:r` y se concede acceso exclusivo al grupo `Policia` con herencia `(OI)(CI)`, y se activa **Access-Based Enumeration nativa** (`New-SmbShare -FolderEnumerationMode AccessBased`) — no una imitación como en Samba, sino la función real de Windows Server, sin tocar ningún archivo de configuración.

**[Fase 8 — Integración del Cliente (Windows 11)](Fases/Fase_8.md):** se crea una **segunda VM** en Hyper-V (`Cliente-Windows11`, Generación 2, 4096 MB RAM, 40 GB disco, TPM 2.0 y Secure Boot activados) conectada al mismo `vSwitch-BOOCHANLAB` con IP fija `10.10.10.20`, se une al dominio con `Add-Computer -DomainName "BOOCHANLAB.LOCAL"`, se instala RSAT y se mapean las carpetas compartidas — demostrando que el modelo de permisos NTFS + ABE se respeta desde el cliente.

**[Auditoría Final — Hardening](Fases/Auditoria_Final.md):** cierre de seguridad con el principio Zero Trust aplicado mediante el **Firewall de Windows Defender con Seguridad Avanzada** dentro del propio servidor (`DefaultInboundAction Block` en el perfil de Dominio, permitiendo solo `10.10.10.0/24`, `10.20.20.0/24` y el puerto WireGuard `51820/udp`), ya que en un laboratorio local no existe un Security Group externo que restringir.

---

## 📊 Datos clave del proyecto

| Concepto | Valor en Bloque 3 (Windows en local) |
| :--- | :--- |
| **Nombre NetBIOS** | `BOOCHANLAB` |
| **Realm (dominio completo)** | `BOOCHANLAB.LOCAL` |
| **FQDN del servidor** | `WindowsServer.BOOCHANLAB.LOCAL` |
| **Red interna / conmutador virtual interno** | `10.10.10.0/24` (servidor `10.10.10.10`, host `10.10.10.1`, cliente Windows `10.10.10.20`) |
| **Conmutador virtual interno de Hyper-V** | `vSwitch-BOOCHANLAB` (tipo Interno, creado manualmente en la Fase 1, sin DHCP propio) |
| **Conmutador de salida a Internet** | `Default Switch` (creado automáticamente por Hyper-V, NAT integrado) |
| **Red del túnel VPN (WireGuard)** | `10.20.20.0/24` (servidor `10.20.20.1`, cliente `10.20.20.2`) |
| **Usuario administrador de Windows Server** | `Administrator` |
| **Usuarios de dominio de ejemplo** | `user1` (grupo `Policia`) · `user2` (grupo `Bomberos`) |
| **Sistema operativo servidor** | Windows Server 2025 Standard (Desktop Experience) |
| **Sistema operativo cliente** | Windows 11 (64-bit) |
| **Nombre de las VMs** | `WindowsServer` (Generación 2, 4096 MB RAM, 64 GB VHDX) · `Cliente-Windows11` (Generación 2, 4096 MB RAM, 40 GB VHDX) |

---

## ⚖️ Comparativa breve: Samba AD DC (V1) vs. AD DS nativo (V1.1)

| Concepto en Bloque 2 (Ubuntu en local) (Samba/Ubuntu) | Equivalente en Bloque 3 (Windows en local) (AD DS/Windows Server) |
| :--- | :--- |
| Samba AD DC (`samba-tool domain provision`) | **AD DS nativo** (`Install-ADDSForest`) |
| Script externo `provision_boochan.sh` | Cmdlet nativo único, sin script ni repositorio externo |
| `winbind` (traductor SID ↔ UID/GID) | No existe — el SID es nativo en todo el ecosistema Windows |
| `setfacl` / `getfacl` (ACLs de Linux) | `icacls` / `Set-Acl` (ACLs NTFS) |
| Access Based Enumeration **emulada** en `smb.conf` | Access-Based Enumeration **nativa** (`New-SmbShare -FolderEnumerationMode AccessBased`) |
| Loop Devices (`dd` + `mkfs.ext4` + `fstab` con `loop`) | **FSRM** (`New-FsrmQuota`) directamente sobre NTFS, sin discos virtuales |
| `ufw` (firewall de Ubuntu, desactivado de serie) | **Firewall de Windows Defender** (activo por defecto en los tres perfiles) |
| VirtualBox + Red Solo Anfitrión (`vboxnet0`, con DHCP que había que desactivar) | Hyper-V + conmutador Interno (`vSwitch-BOOCHANLAB`, sin DHCP de fábrica) |
| Snapshots de VirtualBox | Checkpoints de Hyper-V |
| `nano` (edición de archivos de texto) | PowerShell (cmdlets sobre objetos, no ficheros de configuración planos) |

---

## 📂 Estructura de la carpeta

```
Bloque 3 (Windows en local)/
├── Manual_Bloque_2.1.md         ← este documento (punto de entrada)
├── Fases/
│   ├── Fase_1.md … Fase_8.md     ← las 8 fases del itinerario
│   ├── Auditoria_Final.md        ← cierre de seguridad (hardening con Firewall de Windows Defender)
│   └── Solucionario/             ← respuestas y retos resueltos (1 por fase)
└── 99_Recursos/
    ├── Diccionario_Comandos_Sistema.md    ← comandos PowerShell / AD DS / FSRM
    ├── Comandos_y_Atajos_Hyper-V.md       ← específico de Bloque 3 (Windows en local)
    └── Guía_Errores_y_Resolución.md       ← catálogo de errores por fase
```

---

## 🧭 Recomendación de uso

1. Lee este manual y la advertencia de requisitos (Windows 11 Pro/Enterprise/Education, RAM, disco, BIOS).
2. Sigue las fases **en orden** — son dependientes entre sí (las Fases 4, 5, 7 y 8 son secuenciales; la Fase 8 requiere las Fases 1-7 completas).
3. Si algo falla, antes de bloquearte consulta **[99_Recursos/Guía_Errores_y_Resolución.md](99_Recursos/Guía_Errores_y_Resolución.md)**, organizada por fase, e incluye los problemas específicos de Hyper-V (Windows Home, virtualización BIOS, conmutadores internos, RAM).
4. Para repasar cmdlets de PowerShell/AD DS/FSRM o los comandos propios de Hyper-V, consulta las guías de `99_Recursos/`.
5. Usa **checkpoints de Hyper-V** al terminar cada fase (ver `99_Recursos/Comandos_y_Atajos_Hyper-V.md`) — permiten volver atrás sin repetir toda la práctica si algo se rompe en una fase posterior.

---

> **Nota sobre IPs:** a lo largo del proyecto conviven **tres** rangos, no los confundas: el **conmutador interno `vSwitch-BOOCHANLAB` `10.10.10.0/24`** (el "cable" virtual entre servidor, cliente y host, configurado en la Fase 1), la **red del túnel WireGuard `10.20.20.0/24`** (una capa de cifrado adicional dentro de la anterior, Fase 3) y la red del **`Default Switch`** (dinámica, típicamente `172.x.x.x`, solo para salida a internet de cada VM — nunca se usa para direccionar servicios del dominio).
