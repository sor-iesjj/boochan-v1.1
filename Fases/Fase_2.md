## 🧹 Fase 2: Preparación Inicial del Servidor

### Infraestructura de Servidor Local (Hyper-V)

> **[Módulo: SOR — Sistemas Operativos en Red]**
> **[U.T. 5: Administración en Windows Server - Instalación y Configuración]**
> **[RA.02]** Gestiona usuarios y grupos, interpretando especificaciones y aplicando herramientas del sistema.
>
> **Profesor:** Pedro Navarro Miralles  
> **Correo:** p.navarromiralles2@edu.gva.es  
> **Centro:** IES Jorge Juan (ALICANTE)
>
> **⏱️ Tiempo estimado:** ~1,25 horas (teoría + práctica + retos + troubleshooting)  
> **Requisitos:** VM Hyper-V `WindowsServer` encendida | Conectividad a internet vía `Default Switch` | Consola de Hyper-V o PowerShell Remoto

---

> [!important] 📹 Obligaciones de grabación (LÉEME — es igual en TODAS las fases)
> Esta práctica se **graba entera con OBS**, de principio a fin. No es un repaso al final: quiero ver **cómo lo haces tú**.
> 1. **Prepárate primero (sin grabar):** comprueba lo necesario, **léete el procedimiento entero** y **crea la entrada de apuntes de esta fase** en Obsidian: fichero `v1-1-fase-2-preparacion-inicial-del-servidor.md` dentro de `00_Apuntes/Trimestre_N/B3_Windows_Local/`, con la estructura de la Fase 0.1 y **vacía**. Rellenarla es cosa tuya, después.
> 2. **Arranca OBS y PRESÉNTATE:** *"Hola, me llamo [Nombre], 2.º SMR, y en este vídeo voy a explicar la Fase 2 de Boochan V1.1 — Preparación Inicial del Servidor."* Y **muestra algo que demuestre que eres tú** (tu perfil de GitHub, tu Teams o tu correo `@alu.edu.gva.es`). Di qué vas a hacer.
> 3. **Graba TODO el procedimiento**, explicando cada paso en voz alta mientras lo haces.
> 4. **Timestamps SIEMPRE** en la descripción: `00:00 Presentación` + uno por cada paso.
> 5. **Al terminar:** nombra el vídeo `V1.1 · Fase 2 — Preparación Inicial del Servidor`, súbelo a tu playlist de YouTube **`B3_Windows_Local`** (No listado) y **copia su enlace**.
> 6. **~8-10 min.** Esta fase es más larga que las de prerrequisitos: ve al grano, pero no te saltes pasos. Si se te va mucho, **pártela en dos vídeos** y ponlos los dos en la entrada.
> 7. **El enlace del vídeo va DENTRO de tu entrada de apuntes**, en el apartado `Enlace al vídeo explicativo`. Ahí, no en un papel.
> 8. **La entrega va por la TAREA de Teams.** Abriré una tarea que cubrirá **esta fase y otras**; te llegará notificación con fecha límite.

---

### 🎯 ¿Dónde Estamos?

> [!info] Vienes de Fase 1
> Creaste una máquina virtual con **Windows Server 2025** en Hyper-V, con dos conmutadores virtuales conectados: `Default Switch` (NAT integrado de Hyper-V, para salir a internet) y `vSwitch-BOOCHANLAB` (conmutador interno, host `10.10.10.1/24`, servidor `10.10.10.10/24`). La VM está encendida y accesible desde la Conexión de pantalla de Hyper-V. Pero acaba de instalarse "de fábrica": nombre genérico tipo `WIN-XXXXXXXXXXX`, sin IP fija en el conmutador interno, sin actualizaciones aplicadas.

> [!warning] El Problema
> A diferencia de Ubuntu (donde había que **purgar** Samba preinstalado), Windows Server no trae ningún servicio de directorio ni de archivos preinstalado que estorbe — el "problema" aquí es de otra naturaleza. El servidor tiene un nombre aleatorio que nadie reconocería en un log ni en una consulta DNS, no tiene IP fija en la red donde vivirá el dominio, y puede tener vulnerabilidades de seguridad sin parchear desde el día de creación de la imagen ISO.

> [!success] Objetivo de esta Fase
> **Identidad:** Renombrar el servidor a `WindowsServer`, el nombre que usará todo el proyecto BoochanV1.1. **Red:** Fijar la IP estática `10.10.10.10/24` en el adaptador conectado a `vSwitch-BOOCHANLAB`. **Higiene:** Aplicar Windows Update para partir de un sistema parcheado antes de instalar ningún rol crítico como AD DS (Fase 4).

> [!tip] Hoja de Ruta
> 1. Conectar a la VM (consola de Hyper-V o PowerShell Remoto)
> 2. Renombrar el equipo con `Rename-Computer` a `WindowsServer`
> 3. Configurar la IP estática `10.10.10.10/24` en el adaptador de `vSwitch-BOOCHANLAB` con `New-NetIPAddress`
> 4. Apuntar el DNS del propio adaptador a `127.0.0.1` (se explica por qué, aunque el DNS real no existirá hasta la Fase 4)
> 5. (Opcional, justificado) Activar Escritorio Remoto para administración cómoda
> 6. Instalar actualizaciones de Windows Update
> 7. Reiniciar y verificar identidad y red
>
> **Resultado Final:** Servidor con nombre `WindowsServer`, IP fija `10.10.10.10` en la red interna del laboratorio, y parches de seguridad al día.
> **Siguiente:** Fase 3 (Conectividad VPN) — instalarás WireGuard para Windows para cifrar la comunicación con la futura VM cliente Windows 11.

---

### 📚 Fundamento Teórico Avanzado

> [!abstract] 1. "De fábrica" en Windows Server vs. Linux: no hay que purgar, hay que nombrar
> En BoochanV1 (Ubuntu), la instalación por defecto traía Samba básico, CUPS y otros demonios que había que **purgar agresivamente** porque ocupaban puertos que el futuro Controlador de Dominio necesitaría. **Windows Server no tiene ese problema:** la instalación "Server Core" o "Desktop Experience" no trae ningún rol activado por defecto — ni siquiera AD DS, DNS o Escritorio Remoto están instalados hasta que tú los añades explícitamente con `Install-WindowsFeature`. El trabajo de esta fase no es "demoler", es **dar identidad**: nombre de equipo y dirección IP, los dos datos que todo lo demás (Fase 3, Fase 4) dará por hecho que ya existen.

> [!warning] 2. Por qué el nombre del equipo importa tanto como el FQDN en Linux
> En BoochanV1 configurabas `/etc/hosts` para que el servidor supiera su FQDN completo (`UbuntuServer.BOOCHANLAB.LOCAL`). En Windows Server el equivalente conceptual es el **nombre de equipo** (Computer Name). Cuando en la Fase 4 promociones este servidor a Controlador de Dominio con `Install-ADDSForest`, Windows construirá automáticamente el FQDN del propio servidor concatenando el nombre de equipo con el Realm del dominio: `WindowsServer.BOOCHANLAB.LOCAL`. Si en ese momento el nombre de equipo sigue siendo el genérico `WIN-XXXXXXXXXXX`, el dominio se creará igualmente, pero el servidor tendrá un nombre absurdo para siempre — cambiarlo después de promocionar a Controlador de Dominio es mucho más complicado (requiere herramientas adicionales y reinicios en cadena). Por eso se hace **ahora**, antes de instalar ningún rol.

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
> - **`Default Switch` (Hyper-V):** Conmutador virtual generado automáticamente por Hyper-V que usa NAT para dar salida a internet a las VMs, sin exponerlas directamente. Equivale conceptualmente al adaptador NAT de VirtualBox en BoochanV1.
> - **Conmutador Interno (`vSwitch-BOOCHANLAB`):** Conmutador virtual privado creado a propósito para este laboratorio, visible entre el host y las VMs que lo comparten. Equivale conceptualmente a la Red Solo Anfitrión de VirtualBox en BoochanV1.
> - **Ifindex:** El número identificador único de cada adaptador de red dentro de Windows, necesario para indicarle a `New-NetIPAddress` sobre qué tarjeta concreta actuar.

---

### 🛠️ Procedimiento Práctico (BoochanV1.1)

> [!important] 🔌 Antes de empezar: Conéctate al servidor
> Todos los comandos de esta fase se ejecutan **dentro de tu VM `WindowsServer`**, no en tu PC físico (el host de Hyper-V). Puedes trabajar directamente en la ventana de **Conexión** de Hyper-V Manager (`Conectar...` sobre la VM), o bien, si ya tienes red funcionando, abrir PowerShell en tu PC físico y usar PowerShell Remoto:
> ```powershell
> Enter-PSSession -ComputerName 10.10.10.10 -Credential (Get-Credential)
> ```
> Sustituye por el usuario administrador que creaste durante la instalación de Windows Server en la Fase 1.
>
> > [!tip] 💡 ¿Consola de Hyper-V o PowerShell Remoto?
> > La consola de Hyper-V (`Conectar...`) siempre funciona, incluso si la red todavía no está bien configurada — es la única opción viable en los primeros pasos de esta fase, antes de fijar la IP. PowerShell Remoto es más cómodo (puedes copiar y pegar comandos largos desde tu propio editor) pero requiere que el conmutador interno ya esté operativo y el firewall lo permita. Si tienes dudas de cuál usar, empieza siempre por la consola de Hyper-V.

> [!example] 🎬 Antes de empezar (todavía SIN grabar, y luego arranca)
> Ya conoces el método desde los prerrequisitos, así que va solo el recordatorio:
> 1. **Crea la entrada de apuntes** de esta fase (`v1-1-fase-2-preparacion-inicial-del-servidor.md`) con su estructura, vacía.
> 2. **Léete los 5 pasos** del procedimiento enteros, para no atascarte a mitad del vídeo.
> 3. Ten **OBS** listo y comprueba **pantalla y micrófono**.
>
> Cuando lo tengas: **arranca la grabación, preséntate y muestra tu identidad**. A partir de ahí, **todo queda grabado** — incluido cualquier paso previo de preparación que venga a continuación.

> [!example] Paso 1: Renombrar el Equipo
> Abre PowerShell **como Administrador** dentro de la VM (clic derecho sobre el icono de PowerShell → `Ejecutar como administrador`).
>
> > [!info] 📚 Diccionario de Comandos: Para entender la sintaxis exacta y ver ejemplos de los cmdlets de red y sistema que usaremos en esta fase, consulta el [[Diccionario_Comandos_Sistema]].
>
> ```powershell
> # Comprueba el nombre actual (genérico, tipo WIN-XXXXXXXXXXX)
> $env:COMPUTERNAME
>
> # Renombra el equipo y reinicia para aplicar el cambio
> Rename-Computer -NewName "WindowsServer" -Restart
> ```
>
> > [!tip] 💡 ¿Qué hace este comando?
> > - **`Rename-Computer`:** Cambia el nombre del equipo tanto a nivel NetBIOS como en la configuración de red interna de Windows. A diferencia de Linux (donde bastaba editar `/etc/hostname` y aplicar sin reiniciar), Windows **exige un reinicio completo** para que el nuevo nombre se propague a todos los servicios del sistema.
> > - **`-Restart`:** Evita el paso manual de reiniciar tú mismo; la VM se reiniciará automáticamente en cuanto el cmdlet aplique el cambio.
> >
> > La VM tardará uno o dos minutos en reiniciarse. Vuelve a conectarte con la consola de Hyper-V cuando termine.

> [!example] Paso 2: Configuración de la Identidad de Red (IP Estática)
> Tras el reinicio, vuelve a abrir PowerShell como Administrador. Primero identifica qué adaptador de red corresponde al conmutador interno `vSwitch-BOOCHANLAB`:
> ```powershell
> # Lista todos los adaptadores de red con su índice (ifIndex) y estado
> Get-NetAdapter
> ```
> > [!tip] 💡 ¿Qué adaptador anoto si aparecen varios?
> > Verás **dos adaptadores distintos**, uno por cada conmutador virtual conectado a la VM:
> > - El conectado a `vSwitch-BOOCHANLAB` → sin IP asignada todavía, o con una IP APIPA tipo `169.254.x.x`. **Es el que usaremos.**
> > - El conectado a `Default Switch` → con una IP dinámica asignada por el NAT de Hyper-V, típicamente `172.x.x.x`. No lo toques, ya funciona por DHCP y da salida a internet.
> >
> > Si tienes dudas de cuál es cuál, compara los nombres de conmutador en `Configuración` de la VM en Hyper-V Manager con la columna `InterfaceDescription` de la salida anterior.
>
> Anota el valor de `ifIndex` del adaptador correcto (por ejemplo, `4`) y úsalo en el siguiente comando:
> ```powershell
> # Sustituye 4 por el ifIndex real de tu adaptador conectado a vSwitch-BOOCHANLAB
> New-NetIPAddress -InterfaceIndex 4 -IPAddress 10.10.10.10 -PrefixLength 24
> ```
>
> > [!caution] ⚠️ Si el comando devuelve un error de "objeto ya existe"
> > Si ya habías intentado fijar una IP antes y algo falló a medias, `New-NetIPAddress` puede quejarse de que el objeto ya existe. Elimina la IP anterior antes de reintentar:
> > ```powershell
> > Remove-NetIPAddress -InterfaceIndex 4 -Confirm:$false
> > New-NetIPAddress -InterfaceIndex 4 -IPAddress 10.10.10.10 -PrefixLength 24
> > ```
>
> Ahora fija el DNS de ese mismo adaptador a `127.0.0.1` — el propio servidor:
> ```powershell
> Set-DnsClientServerAddress -InterfaceIndex 4 -ServerAddresses "127.0.0.1"
> ```
>
> > [!important] 💡 ¿Por qué apuntar el DNS a `127.0.0.1` si todavía no hay servicio DNS instalado?
> > Es una preparación deliberada para la Fase 4. Cuando promociones el servidor a Controlador de Dominio con `Install-ADDSForest -InstallDNS`, el propio asistente instalará y activará el servicio **DNS Server** en esta misma máquina. Dejar el adaptador ya apuntando a `127.0.0.1` desde ahora evita un paso de reconfiguración posterior y refuerza la idea de que, en un dominio Active Directory, **el Controlador de Dominio se consulta siempre a sí mismo** para resolver nombres del dominio — el mismo principio que en BoochanV1 se lograba con `chattr +i` sobre `resolv.conf`. Hasta la Fase 4, este ajuste no tiene efecto práctico (todavía no hay ningún servicio DNS escuchando en el `127.0.0.1` de esta VM), pero deja el terreno preparado.
>
> Verifica la configuración aplicada:
> ```powershell
> Get-NetIPAddress -InterfaceIndex 4 -AddressFamily IPv4
> Get-DnsClientServerAddress -InterfaceIndex 4
> ```

> [!example] Paso 3 (Opcional, justificado): Activar Escritorio Remoto
> A partir de ahora vas a administrar el servidor con mucha frecuencia. Si prefieres trabajar desde una ventana de Escritorio Remoto en lugar de la consola de Hyper-V (más cómoda para copiar/pegar y usar varias ventanas), actívalo:
> ```powershell
> # Habilita las conexiones de Escritorio Remoto
> Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name "fDenyTSConnections" -Value 0
>
> # Habilita la regla de firewall correspondiente
> Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
> ```
> > [!tip] 💡 ¿Es esto imprescindible?
> > No. Es totalmente opcional y no afecta a ninguna fase posterior del proyecto. Lo justificamos aquí porque, a diferencia de SSH en Linux (que ya viene instalado y activo por defecto tras marcar la casilla en el instalador), Windows Server **no tiene ningún servicio de administración remota activo de fábrica** salvo que lo actives explícitamente. Si prefieres seguir trabajando siempre desde la consola de Hyper-V, puedes saltarte este paso sin ningún problema.
> >
> > **Nota de seguridad:** en un entorno de producción real, activar RDP siempre debe ir acompañado de restringir el acceso por IP o por VPN (como harás en la Fase 3). En este laboratorio interno, `vSwitch-BOOCHANLAB` ya aísla el tráfico de la red del instituto.

> [!example] Paso 4: Instalación de Actualizaciones de Windows Update
> Antes de instalar cualquier rol crítico como AD DS (Fase 4), parchea el sistema. El módulo `PSWindowsUpdate` no viene instalado por defecto; lo instalamos desde el repositorio oficial de PowerShell Gallery (usa el `Default Switch`, que da salida a internet):
> ```powershell
> # Instala el proveedor NuGet si el sistema lo solicita
> Install-PackageProvider -Name NuGet -MinimumVersion 2.8.5.201 -Force
>
> # Instala el módulo de gestión de Windows Update
> Install-Module -Name PSWindowsUpdate -Force
>
> # Busca e instala todas las actualizaciones disponibles, reiniciando si hace falta
> Get-WindowsUpdate -Install -AcceptAll -AutoReboot
> ```
>
> > [!caution] ⚠️ Este proceso puede tardar bastante
> > Dependiendo de cuántas actualizaciones haya pendientes desde la imagen ISO original, este paso puede tardar entre 10 y 40 minutos, e incluir uno o varios reinicios automáticos (por el parámetro `-AutoReboot`). Es normal. No apagues la VM manualmente durante este proceso.
> >
> > **Si `Install-Module` falla por falta de conexión:** comprueba que el adaptador `Default Switch` está conectado (`Configuración de la VM → Redes` en Hyper-V Manager) y que puedes hacer `Test-Connection 8.8.8.8` desde dentro de la VM. El conmutador interno `vSwitch-BOOCHANLAB` (`10.10.10.10`) **no** da salida a internet por diseño — solo el `Default Switch` lo hace.
>
> Cuando termine, verifica que no quedan actualizaciones pendientes:
> ```powershell
> Get-WindowsUpdate
> ```
> Si la lista sale vacía, el sistema está al día.

> [!example] Paso 5: Verificación Final de Identidad y Red
> Confirma que todo quedó correctamente aplicado:
> ```powershell
> # Debe devolver: WindowsServer
> $env:COMPUTERNAME
>
> # Debe mostrar 10.10.10.10/24 en el adaptador de vSwitch-BOOCHANLAB
> Get-NetIPAddress -AddressFamily IPv4 | Where-Object { $_.IPAddress -like "10.10.10.*" }
> ```

---

### 🚩 Resolución de Problemas y Evaluación

> [!bug] Troubleshooting (¿Algo no va bien?)
> | Problema | Causa Probable | Solución Sugerida |
> | :--- | :--- | :--- |
> | `Rename-Computer` no pide reinicio y el nombre no cambia. | Se ejecutó sin permisos de administrador. | Cierra PowerShell y vuelve a abrirlo con `Ejecutar como administrador`. Repite el comando. |
> | `New-NetIPAddress` da error "no se puede encontrar el objeto". | El `ifIndex` indicado no corresponde a ningún adaptador existente. | Ejecuta `Get-NetAdapter` de nuevo y confirma el número correcto antes de repetir el comando. |
> | La IP `10.10.10.10` no responde a `ping` desde el host. | El adaptador virtual de la VM no está conectado al conmutador `vSwitch-BOOCHANLAB` correcto en la configuración de Hyper-V. | En Hyper-V Manager: `Configuración de la VM → Redes` y confirma que el adaptador apunta al conmutador correcto. |
> | `Install-Module -Name PSWindowsUpdate` falla o se queda colgado. | El adaptador `Default Switch` no tiene salida a internet, o el repositorio de PowerShell Gallery no está confiado. | Comprueba `Test-Connection 8.8.8.8`. Si pide confirmar el repositorio como "no confiable", responde `S` (Sí) o añade `-Force` al comando. |
> | Escritorio Remoto no conecta tras activarlo. | El firewall bloquea la conexión, o el usuario no pertenece al grupo de Usuarios de Escritorio remoto. | Repite `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` y comprueba que el usuario es Administrador local. |

> [!help] Preguntas Críticas (Autoevaluación)
> 1. ¿Por qué en Windows Server no hace falta "purgar" nada, a diferencia de Ubuntu Server en BoochanV1?
> 2. ¿Qué ocurre si promocionas el servidor a Controlador de Dominio (Fase 4) sin haberlo renombrado antes? ¿Por qué es tan importante hacerlo en este orden?
> 3. ¿Por qué configuramos el DNS del adaptador a `127.0.0.1` en esta fase, si el servicio DNS todavía no existe?
> 4. ¿Qué diferencia hay conceptualmente entre `Default Switch` y `vSwitch-BOOCHANLAB`? Relaciónalo con el NAT y la Red Solo Anfitrión de VirtualBox en BoochanV1.
> 5. 🔬 **Reto práctico:** Ejecuta `Get-NetIPConfiguration` y compara la salida con `Get-NetIPAddress`. ¿Qué información adicional aporta el primer comando (puerta de enlace, DNS) que el segundo no muestra directamente?
> 6. 🔬 **Reto práctico:** Antes de fijar la IP estática, ¿qué tipo de dirección tenía el adaptador de `vSwitch-BOOCHANLAB` (pista: revisa si empezaba por `169.254`)? Busca qué significa una IP APIPA y por qué aparece cuando no hay ni DHCP ni configuración manual.

---

> [!caution] 🛑 Auditoría y Evaluación (RA.02)
> El alumno debe demostrar que el servidor tiene el nombre e IP correctos antes de avanzar. **Riesgo Crítico:** Si el nombre de equipo no es `WindowsServer` antes de la Fase 4, el FQDN del propio Controlador de Dominio quedará con un nombre erróneo de forma permanente.

> [!success] 🏁 Punto de Control (Antes de seguir)
> - [ ] ¿`$env:COMPUTERNAME` devuelve exactamente `WindowsServer`?
> - [ ] ¿`Get-NetIPAddress` muestra `10.10.10.10/24` en el adaptador de `vSwitch-BOOCHANLAB`?
> - [ ] ¿El DNS de ese mismo adaptador apunta a `127.0.0.1`?
> - [ ] ¿`Get-WindowsUpdate` no muestra actualizaciones pendientes?

---

### ✅ Entregables y cierre

> [!abstract] Qué tienes que tener hecho al acabar esta fase
> | Entregable | Dónde vive | Qué debe contener |
> | :--- | :--- | :--- |
> | **Entrada de apuntes** | `00_Apuntes/Trimestre_N/B3_Windows_Local/v1-1-fase-2-preparacion-inicial-del-servidor.md` | Estructura completa + **respuestas a las Preguntas Críticas y al 🔬 Reto** + **enlace del vídeo** |
> | **Vídeo** | Playlist `B3_Windows_Local` (No listado) | Nombrado `V1.1 · Fase 2 — Preparación Inicial del Servidor`, con presentación, identidad y timestamps |
> | **Repositorio** | Tu repo de apuntes en GitHub | La entrada, subida con `git add` → `commit` → `push` |
>
> > [!danger] ⚠️ Las respuestas van en la ENTRADA, no en un documento aparte
> > Las **Preguntas Críticas** y el **🔬 Reto** de más arriba no son decorativos: son la parte de la fase que demuestra que has entendido lo que has hecho, y no solo que has sabido copiar comandos. Se contestan **con tus palabras**, en el apartado `Respuesta a las preguntas` de tu entrada.
> > Una fase con el procedimiento perfecto y las preguntas en blanco está **incompleta**.
>
> > [!info] 🏷️ Por qué el nombre lleva `V1.1` delante
> > Porque el proyecto Boochan existe en **varias versiones** (VirtualBox, Hyper-V, Azure, AWS…) y algunas comparten bloque y playlist. Sin la etiqueta, la Fase 4 de Azure y la de AWS se llamarían **exactamente igual** y no habría forma de distinguirlas. Con ella, tu carpeta y tu playlist dicen siempre **qué versión hiciste**.
>
> > [!success] 🎯 Criterio de éxito
> > Abro tu repositorio, encuentro la entrada de esta fase, y dentro está: qué has hecho, qué has entendido, qué dudas te han quedado y el enlace al vídeo donde se te ve haciéndolo. Si falta el enlace o faltan las respuestas, la fase **no cuenta como entregada**.
>
> > [!tip] 💡 ¿Y si la fase te ha llevado tres clases?
> > **Una fase, una entrada.** No creas un fichero por día: abres el mismo y sigues escribiendo. Haz `commit` y `push` **al terminar cada sesión**, para no perder nunca más de un día de trabajo.
