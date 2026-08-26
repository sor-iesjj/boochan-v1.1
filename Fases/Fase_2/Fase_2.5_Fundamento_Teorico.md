## Fase 2 · Apartado 5 — 📚 Fundamento teórico

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Preparación Inicial del Servidor**
> 🧭 Índice de la fase: [[Fase_2]]
>
> **📍 Cuándo se lee:** **Antes de teclear.** Los conceptos que necesitas.

---

> [!abstract] 1. "De fábrica" en Windows Server vs. Linux: no hay que purgar, hay que nombrar
> En Bloque 2 (Ubuntu en local) (Ubuntu), la instalación por defecto traía Samba básico, CUPS y otros demonios que había que **purgar agresivamente** porque ocupaban puertos que el futuro Controlador de Dominio necesitaría. **Windows Server no tiene ese problema:** la instalación "Server Core" o "Desktop Experience" no trae ningún rol activado por defecto — ni siquiera AD DS, DNS o Escritorio Remoto están instalados hasta que tú los añades explícitamente con `Install-WindowsFeature`. El trabajo de esta fase no es "demoler", es **dar identidad**: nombre de equipo y dirección IP, los dos datos que todo lo demás (Fase 3, Fase 4) dará por hecho que ya existen.

> [!warning] 2. Por qué el nombre del equipo importa tanto como el FQDN en Linux
> En Bloque 2 (Ubuntu en local) configurabas `/etc/hosts` para que el servidor supiera su FQDN completo (`UbuntuServer.BOOCHANLAB.LOCAL`). En Windows Server el equivalente conceptual es el **nombre de equipo** (Computer Name). Cuando en la Fase 4 promociones este servidor a Controlador de Dominio con `Install-ADDSForest`, Windows construirá automáticamente el FQDN del propio servidor concatenando el nombre de equipo con el Realm del dominio: `WindowsServer.BOOCHANLAB.LOCAL`. Si en ese momento el nombre de equipo sigue siendo el genérico `WIN-XXXXXXXXXXX`, el dominio se creará igualmente, pero el servidor tendrá un nombre absurdo para siempre — cambiarlo después de promocionar a Controlador de Dominio es mucho más complicado (requiere herramientas adicionales y reinicios en cadena). Por eso se hace **ahora**, antes de instalar ningún rol.

> [!tip] 3. IP estática con PowerShell: el equivalente a Netplan
> En Ubuntu editabas un fichero YAML en `/etc/netplan/`. En Windows Server no hay fichero de configuración manual que editar a mano: se usa el cmdlet `New-NetIPAddress`, que escribe directamente en el registro de configuración de red de Windows. Es un cambio de paradigma importante para el alumno acostumbrado a "editar ficheros de texto": en Windows, la administración por PowerShell manipula objetos y propiedades del sistema, no ficheros planos.

> [!info] 4. ¿Dónde queda el "`/etc/hosts`" de Windows?
> Windows Server también tiene un archivo equivalente, `C:\Windows\System32\drivers\etc\hosts`, pero **no lo vamos a tocar en esta fase, y probablemente nunca en este proyecto**. La razón es que, en cuanto promociones el servidor a Controlador de Dominio en la Fase 4, el propio servicio **DNS Server** (que se instala junto con AD DS) se convertirá en la fuente de verdad para resolver `WindowsServer.BOOCHANLAB.LOCAL` y cualquier otro nombre del dominio — de forma dinámica y automática, sin mantenimiento manual de ficheros. Edita `hosts` a mano solo si algún día necesitas una excepción puntual; para el funcionamiento normal del dominio, el DNS del propio Controlador de Dominio lo resuelve todo.

> [!important] 5. Windows Update antes de instalar roles críticos
> Instalar AD DS (Fase 4) sobre un sistema sin parchear es una mala práctica que en producción podría dejar el Controlador de Dominio expuesto a vulnerabilidades conocidas desde el primer día. Aunque tu laboratorio esté aislado en `vSwitch-BOOCHANLAB` sin salida a internet, el hábito profesional correcto es siempre el mismo: **actualizar primero, instalar roles después**.

### 📖 Diccionario de Conceptos Clave

> [!quote] Terminología Profesional
> - **Rename-Computer:** Cmdlet de PowerShell que cambia el nombre NetBIOS/DNS del equipo. Requiere reinicio para aplicarse.
> - **New-NetIPAddress:** Cmdlet que asigna una dirección IP estática a un adaptador de red concreto.
> - **Set-DnsClientServerAddress:** Cmdlet que fija qué servidor DNS debe consultar un adaptador de red.
> - **`Default Switch` (Hyper-V):** Conmutador virtual generado automáticamente por Hyper-V que usa NAT para dar salida a internet a las VMs, sin exponerlas directamente. Equivale conceptualmente al adaptador NAT de VirtualBox en Bloque 2 (Ubuntu en local).
> - **Conmutador Interno (`vSwitch-BOOCHANLAB`):** Conmutador virtual privado creado a propósito para este laboratorio, visible entre el host y las VMs que lo comparten. Equivale conceptualmente a la Red Solo Anfitrión de VirtualBox en Bloque 2 (Ubuntu en local).
> - **Ifindex:** El número identificador único de cada adaptador de red dentro de Windows, necesario para indicarle a `New-NetIPAddress` sobre qué tarjeta concreta actuar.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_2.4_Donde_Estamos]] | [[Fase_2]] | [[Fase_2.6_Procedimiento]] |
