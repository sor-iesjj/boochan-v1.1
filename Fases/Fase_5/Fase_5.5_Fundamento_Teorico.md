## Fase 5 · Apartado 5 — 📚 Fundamento teórico

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Gestión de Identidades (Usuarios y Grupos en Active Directory)**
> 🧭 Índice de la fase: [[Fase_5]]
>
> **📍 Cuándo se lee:** **Antes de teclear.** Los conceptos que necesitas.

---

> [!abstract] 1. Una Simplificación Real (no inventada)
> En **Bloque 2 (Ubuntu en local)** (Ubuntu + Samba AD DC), esta misma fase requería instalar y configurar **winbind**, un servicio "traductor" que convertía el **SID** de Windows en un **UID/GID** de Linux, porque el sistema de archivos ext4 solo entiende números Unix. Aquí, sobre **Windows Server 2025 con AD DS nativo**, ese paso **no existe y no hace falta**. Los usuarios de Active Directory ya son, de fábrica, objetos nativos del mismo ecosistema que gestiona el sistema de archivos NTFS: no hay dos "idiomas" que traducir, porque el controlador de dominio, el servidor de archivos y el sistema operativo cliente son todos del mismo fabricante y hablan el mismo protocolo de identidad (SID) de principio a fin. Lo que en Samba era un puente necesario entre dos mundos, en Windows nativo es directamente el mismo mundo.

> [!info] 2. Unidades Organizativas (OU): la carpeta de las identidades
> Una **OU** es un contenedor dentro de Active Directory que permite organizar usuarios, grupos y equipos de forma jerárquica — y, sobre todo, permite aplicar políticas (GPOs) o delegar permisos administrativos a un subconjunto concreto del dominio. No confundas una OU con un grupo: la OU organiza *dónde vive* el objeto dentro del árbol de AD; el grupo organiza *a qué tiene acceso*. Un usuario pertenece a **una sola OU** (su ubicación), pero puede ser miembro de **varios grupos** (sus permisos).

### 📖 Diccionario de Conceptos Clave

> [!quote] Terminología de Identidades
> - **SID (Security Identifier):** El identificador único y permanente que Windows asigna a cada usuario, grupo o equipo del dominio. Es el equivalente funcional al UID de Linux, pero nativo de todo el ecosistema Windows — no necesita traducción.
> - **OU (Organizational Unit):** Contenedor jerárquico de AD para organizar objetos y aplicar políticas.
> - **Grupo de Seguridad:** Conjunto de usuarios al que se le asignan permisos de forma colectiva, en lugar de usuario por usuario.
> - **Ámbito Global (Global Scope):** El tipo de grupo más habitual para agrupar usuarios de un mismo dominio; es el equivalente que usaremos aquí.
> - **`New-ADUser` / `New-ADGroup` / `New-ADOrganizationalUnit`:** Los cmdlets de PowerShell (módulo `ActiveDirectory`) que sustituyen a la "navaja suiza" `samba-tool` de Samba.

---

### 🔓 Redes de Hyper-V

> [!info] ℹ️ Sin cambios de red en esta fase
> El conmutador interno **`vSwitch-BOOCHANLAB`** (servidor en `10.10.10.10/24`) ya permite todo el tráfico necesario para AD DS desde la **Fase 4** (LDAP, Kerberos, DNS). No tienes que tocar la configuración de ningún conmutador virtual ni del Firewall de Windows Defender en esta fase — la gestión de usuarios y grupos se hace en local, en la consola del servidor o por PowerShell remoto desde el host, y no abre puertos nuevos.
>
> Si vas a administrar el servidor por PowerShell remoto desde el host Hyper-V en lugar de la consola de la VM, recuerda que necesitas WinRM habilitado (`Enable-PSRemoting`) y conectividad por el conmutador `Default Switch` (NAT) o por `vSwitch-BOOCHANLAB` si el host tiene la IP `10.10.10.1`.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_5.4_Donde_Estamos]] | [[Fase_5]] | [[Fase_5.6_Procedimiento]] |
