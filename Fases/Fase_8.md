## 💻 Fase 8: Integración del Cliente (Windows 11)

### Infraestructura de Laboratorio Local (Hyper-V)

> **[Módulo: SOR — Sistemas Operativos en Red]**
> **[U.T. 10: Windows Server como servidor de dominio / Windows 11 como cliente de dominio]**
> **[RA.06]** Realiza tareas de integración de sistemas operativos libres y propietarios.
>
> **Profesor:** Pedro Navarro Miralles  
> **Correo:** p.navarromiralles2@edu.gva.es  
> **Centro:** IES Jorge Juan (ALICANTE)
>
> **⏱️ Tiempo estimado:** ~2 horas (creación de VM + teoría + práctica + retos + troubleshooting)  
> **Requisitos:** Hyper-V habilitado en el equipo | ISO de Windows 11 | 4 GB RAM libres para la nueva VM | 40 GB de disco libres | `WindowsServer` con AD DS completo (Fases 1-7)

---

> [!important] 📹 Obligaciones de grabación (LÉEME — es igual en TODAS las fases)
> Esta práctica se **graba entera con OBS**, de principio a fin. No es un repaso al final: quiero ver **cómo lo haces tú**.
> 1. **Prepárate primero (sin grabar):** comprueba lo necesario, **léete el procedimiento entero** y **crea la entrada de apuntes de esta fase** en Obsidian: fichero `v1-1-fase-8-integracion-del-cliente-windows-11.md` dentro de `00_Apuntes/Trimestre_N/B3_Windows_Local/`, con la estructura de la Fase 0.1 y **vacía**. Rellenarla es cosa tuya, después.
> 2. **Arranca OBS y PRESÉNTATE:** *"Hola, me llamo [Nombre], 2.º SMR, y en este vídeo voy a explicar la Fase 8 de Boochan V1.1 — Integración del Cliente (Windows 11)."* Y **muestra algo que demuestre que eres tú** (tu perfil de GitHub, tu Teams o tu correo `@alu.edu.gva.es`). Di qué vas a hacer.
> 3. **Graba TODO el procedimiento**, explicando cada paso en voz alta mientras lo haces.
> 4. **Timestamps SIEMPRE** en la descripción: `00:00 Presentación` + uno por cada paso.
> 5. **Al terminar:** nombra el vídeo `V1.1 · Fase 8 — Integración del Cliente (Windows 11)`, súbelo a tu playlist de YouTube **`B3_Windows_Local`** (No listado) y **copia su enlace**.
> 6. **~8-10 min.** Esta fase es más larga que las de prerrequisitos: ve al grano, pero no te saltes pasos. Si se te va mucho, **pártela en dos vídeos** y ponlos los dos en la entrada.
> 7. **El enlace del vídeo va DENTRO de tu entrada de apuntes**, en el apartado `Enlace al vídeo explicativo`. Ahí, no en un papel.
> 8. **La entrega va por la TAREA de Teams.** Abriré una tarea que cubrirá **esta fase y otras**; te llegará notificación con fecha límite.

---

### 🎯 ¿Dónde Estamos?

> [!info] Vienes de Fase 7
> El servidor Windows Server 2025 es ahora un "reino" completo: dominio `BOOCHANLAB.LOCAL`, usuarios, grupos, discos protegidos, y permisos NTFS granulares. Todo está funcionando perfectamente desde PowerShell y desde el Administrador del servidor. Sin embargo, todavía no existe ningún cliente que se beneficie de ese dominio — solo hay una VM en Hyper-V: `WindowsServer`. Ahora toca crear una **segunda VM**, esta vez con Windows 11, para que los usuarios del aula tengan un puesto de trabajo real.

> [!warning] El Problema
> Un cliente recién instalado y un Controlador de Dominio hablan el mismo idioma (ambos son Windows), pero antes de confiar el uno en el otro deben cumplirse varias condiciones: (1) el cliente debe encontrar el servidor por DNS, (2) sincronizar el reloj exactamente (Kerberos rechaza diferencias > 5 minutos), (3) establecer una "relación de confianza" registrándose en Active Directory, (4) permitir que los usuarios inicien sesión con sus credenciales de dominio. Si algo falla, el usuario ve "No se puede encontrar el dominio" o "Error de relación de confianza".

> [!success] Objetivo de esta Fase
> **Crear una VM de Windows 11 en Hyper-V y unirla al dominio BOOCHANLAB.LOCAL**, de forma que los usuarios puedan iniciar sesión con sus credenciales de dominio (ej. `BOOCHANLAB\user1`) y acceder a las carpetas compartidas del servidor con los permisos que se les asignaron en fases anteriores. Es el momento de la verdad: la infraestructura completa (servidor + cliente), ambas viviendo como VMs dentro del mismo host Hyper-V, funcionando en sinergia.

> [!tip] Hoja de Ruta
> 1. **Crear la VM cliente:** Windows 11, generación 2, 4 GB RAM, 40 GB de disco, dos adaptadores de red virtuales conectados a `vSwitch-BOOCHANLAB` y `Default Switch`
> 2. **Instalar Windows 11** en la nueva VM (si no la tenías ya preparada)
> 3. **Configurar IP y DNS:** IP fija `10.10.10.20` en el adaptador conectado a `vSwitch-BOOCHANLAB`, DNS apuntando a `10.10.10.10` (el servidor)
> 4. **Sincronizar reloj:** Ejecutar `w32tm /resync /force` para emparejar la hora exactamente con el servidor
> 5. **Unir al dominio:** Con `Add-Computer -DomainName "BOOCHANLAB.LOCAL" -Restart` desde PowerShell, o vía Configuración → Cuentas → Acceso profesional o educativo → Conectar
> 6. **Reiniciar Windows:** Obligatorio para aplicar los cambios de dominio
> 7. **Primer login:** Iniciar sesión con `BOOCHANLAB\user1` y su contraseña desde la pantalla de inicio
> 8. **Instalar RSAT:** Herramientas administrativas para gestionar usuarios/grupos desde Windows 11 gráficamente
> 9. **Mapear carpetas de red:** Conectar `\\WindowsServer.BOOCHANLAB.LOCAL\prueba1` y `prueba3` como unidades de red (Z:, por ejemplo)
>
> **Resultado Final:** Windows 11 es ahora un cliente legítimo del dominio, viviendo como una VM más dentro de tu host Hyper-V. Los usuarios pueden iniciar sesión, acceder a carpetas según sus permisos de grupo, y crear archivos que el servidor reconoce automáticamente.
> **Siguiente:** Fase completada — el proyecto es funcional de extremo a extremo. Servidor Windows Server como DC, usuarios en AD, almacenamiento seguro, y clientes Windows 11 integrados. Solo queda la Auditoría Final de seguridad.

---

### 📚 Fundamento Teórico

> [!abstract] 1. Dos VMs, un mismo conmutador virtual interno
> A diferencia de un despliegue en la nube (donde el cliente Windows sería un PC físico del aula conectándose por Internet y VPN), aquí **el cliente Windows 11 es otra máquina virtual** dentro del mismo Hyper-V que el servidor. Ambas VMs comparten exactamente el mismo **conmutador virtual interno `vSwitch-BOOCHANLAB`** — el que ya creaste en la Fase 1 (tipo Interno, host con IP `10.10.10.1/24` en `vEthernet (vSwitch-BOOCHANLAB)`, servidor con IP `10.10.10.10/24`) — un cable de red virtual que conecta servidor, cliente y tu propio ordenador (host). Esto es clave porque los equipos de Consellería de las aulas no dan permisos de administrador sobre el sistema físico (el host): todo lo que se pueda tocar o romper debe vivir *dentro* de las VMs, nunca en el host.

> [!important] 2. ¿Por qué esta vez NO hace falta VPN?
> En BoochanV2/V3 (servidor en la nube), el cliente Windows estaba en un PC físico distinto, conectado a Internet, y necesitaba el túnel WireGuard para "entrar" en la red privada del servidor. Aquí no: el cliente Windows 11 **ya vive dentro del mismo conmutador `vSwitch-BOOCHANLAB` que el servidor** (`10.10.10.0/24`), así que hablan directamente, sin cifrado adicional ni túnel de por medio. El túnel WireGuard (`10.20.20.1` / `10.20.20.2`) que configuraste en fases anteriores sigue existiendo — pero es para el acceso *remoto* de administración desde tu equipo host, no para que el cliente de dominio funcione.

> [!warning] 3. Sincronización Horaria (NTP)
> Kerberos (el sistema de tickets) utiliza marcas de tiempo para evitar ataques. Si el reloj del PC y el del Servidor varían más de **5 minutos (Clock Skew)**, la comunicación se cortará por seguridad y no podrás iniciar sesión. Esto es especialmente fácil que ocurra en Hyper-V: las VMs apagadas o guardadas (*saved state*) pierden la noción del tiempo real y hay que forzar la resincronización al arrancarlas.

> [!important] 4. DNS: El Guía de la Red
> Windows debe usar el DNS del servidor (`10.10.10.10`) para poder encontrar al "Rey" (el Controlador de Dominio, que en Windows Server además es el propio servidor DNS del dominio). Si usa el DNS que le entregue por DHCP el adaptador `Default Switch` (que apunta a Internet), jamás encontrará el servidor `BOOCHANLAB.LOCAL`.

### 📖 Diccionario de Conceptos Clave

> [!quote] Integración de Clientes
> - **Unirse al Dominio:** Proceso de registrar un ordenador cliente en la base de datos central del Directorio Activo (creando su cuenta de equipo).
> - **Clock Skew:** El desfase de tiempo máximo permitido por seguridad (300 segundos = 5 minutos).
> - **RSAT:** Herramientas de administración remota para gestionar el dominio Windows Server desde la interfaz gráfica de Windows 11.
> - **Add-Computer:** Cmdlet de PowerShell que une un equipo a un dominio Active Directory.
> - **`vSwitch-BOOCHANLAB` (Conmutador Virtual Interno):** Conmutador virtual de Hyper-V creado en la Fase 1, tipo *Interno* (Internal), que crea una red privada entre el host y las VMs que se conectan a él — no sale a Internet por sí solo, pero sí es visible desde el host (adaptador `vEthernet (vSwitch-BOOCHANLAB)`, IP `10.10.10.1/24`).
> - **`Default Switch`:** Conmutador virtual que Hyper-V crea automáticamente al instalarse, con NAT integrado hacia la red del host — da salida a Internet a cualquier VM conectada a él.

---

### 🖥️ Creación de la VM Cliente (Hyper-V)

> [!example] 🎬 Antes de empezar (todavía SIN grabar, y luego arranca)
> Ya conoces el método desde los prerrequisitos, así que va solo el recordatorio:
> 1. **Crea la entrada de apuntes** de esta fase (`v1-1-fase-8-integracion-del-cliente-windows-11.md`) con su estructura, vacía.
> 2. **Léete los 6 pasos** del procedimiento enteros, para no atascarte a mitad del vídeo.
> 3. Ten **OBS** listo y comprueba **pantalla y micrófono**.
>
> Cuando lo tengas: **arranca la grabación, preséntate y muestra tu identidad**. A partir de ahí, **todo queda grabado** — incluido cualquier paso previo de preparación que venga a continuación.

> [!example] Paso 0: Crear la máquina virtual Windows 11
> Antes de tocar nada de dominio, necesitas una segunda VM. Ábrela así, desde el **Administrador de Hyper-V** (o con PowerShell):
>
> 1. En Hyper-V Manager, botón derecho sobre el host → **Nuevo** → **Máquina virtual**.
> 2. **Nombre:** `Cliente-Windows11`.
> 3. **Generación:** **Generación 2** (requerida por Windows 11, que exige UEFI y Secure Boot).
> 4. **Memoria:** `4096 MB` (4 GB). Es el mínimo razonable para que Windows 11 no vaya "a tirones" dentro de una VM; si tu equipo host tiene 16 GB o más, puedes subir a 6144 MB. Puedes dejar activada la memoria dinámica con un mínimo de 2048 MB.
> 5. **Procesadores virtuales:** 2 vCPU (Windows 11 exige al menos 2 núcleos lógicos para instalarse).
> 6. **Configuración de redes (asistente):** en el paso de red del asistente, conecta el primer adaptador a **`vSwitch-BOOCHANLAB`** (el segundo lo añadirás a mano en el Paso 0.1, el asistente solo permite uno).
> 7. **Disco duro virtual:** crea uno nuevo, formato `.vhdx`, tamaño **40 GB** (expansión dinámica, no ocupa los 40 GB reales hasta que se necesiten — importante si tu disco del host anda justo de espacio).
> 8. **Opciones de instalación:** "Instalar un sistema operativo desde un archivo de imagen de arranque" → selecciona la ISO de Windows 11.
> 9. Al terminar el asistente, antes de arrancar la VM, ve a **Configuración de la VM → Seguridad** y comprueba que **Secure Boot** está activado (plantilla "Microsoft Windows") y que **TPM virtual** está habilitado — Windows 11 los exige para instalarse.
> 10. Arranca la VM e instala el sistema con una **cuenta local** (no uses cuenta Microsoft — así evitas depender de Internet durante la instalación; en el asistente de configuración de Windows 11 usa `Sin conexión a internet para la instalación (I don't have internet)` si es necesario).
>
> > [!tip] 💡 ¿Por qué 4 GB de RAM y 40 GB de disco?
> > Es la configuración mínima recomendada por Microsoft para Windows 11 (4 GB RAM / 64 GB disco), ajustada a la baja en disco porque en este laboratorio no vamos a instalar software pesado adicional — solo el sistema, RSAT y las herramientas de red. Si tu equipo host tiene recursos de sobra, generosidad extra en RAM (6-8 GB) hace que la experiencia sea más fluida.

> [!example] Paso 0.1: Configurar los dos adaptadores de red de la VM
> Con la VM apagada, ve a **Configuración de la VM → Agregar hardware → Adaptador de red** (para añadir el segundo) y configura **dos adaptadores** en total:
>
> | Adaptador | Conmutador virtual | Para qué sirve |
> | :--- | :--- | :--- |
> | **Adaptador de red 1** | **`vSwitch-BOOCHANLAB`** — el mismo conmutador interno que ya creaste en la Fase 1 | Hablar con el servidor: dominio, DNS, SMB, Kerberos |
> | **Adaptador de red 2** | **`Default Switch`** — el conmutador NAT que Hyper-V crea de fábrica | Salida a Internet: activación de Windows, Windows Update, descarga de RSAT |
>
> > [!important] ⚠️ Selecciona exactamente `vSwitch-BOOCHANLAB` y `Default Switch`, no crees conmutadores nuevos
> > No hace falta crear ningún conmutador nuevo ni inventar un nombre propio: en el desplegable "Conmutador virtual" del Adaptador de red 1, elige **`vSwitch-BOOCHANLAB`** — el mismo conmutador interno que configuraste manualmente en la Fase 1 y al que ya está conectado el servidor `WindowsServer`. En el Adaptador de red 2, elige **`Default Switch`**, el que ya viene preinstalado con Hyper-V. Al compartir exactamente el mismo conmutador interno, servidor, cliente y tu propio ordenador (a través de `vEthernet (vSwitch-BOOCHANLAB)`) se ven entre sí sin ningún paso adicional. Usar un conmutador distinto al de la Fase 1 (por ejemplo, crear uno nuevo "por probar") es el error más habitual de esta fase — el cliente se instalaría bien, pero jamás encontraría al servidor.
>
> > [!tip] 💡 ¿Por qué añadimos `Default Switch` si el proyecto es "todo local"?
> > Decisión de diseño: sin salida a Internet, Windows 11 no puede activarse, no puede descargar actualizaciones ni instalar las **RSAT** (Paso 8, más abajo, requiere descargar un paquete desde los servidores de Microsoft). El adaptador conectado a `Default Switch` resuelve esto sin comprometer la seguridad del laboratorio: `Default Switch` usa NAT, una salida *unidireccional* — nadie desde fuera puede entrar hacia la VM a través de él salvo que configures explícitamente un reenvío de puertos, cosa que no vamos a hacer en el cliente. El tráfico de dominio (DNS, Kerberos, SMB) sigue viajando exclusivamente por el adaptador conectado a `vSwitch-BOOCHANLAB`, nunca por `Default Switch`.

---

### 🛠️ Procedimiento Práctico

> [!example] Paso 1: Configuración de IP y DNS en Windows
> Con Windows 11 ya instalado y arrancado, configura el adaptador conectado a `vSwitch-BOOCHANLAB` con una IP fija dentro del rango del servidor:
>
> 1. Haz clic en el icono de **Red** de la barra de tareas → **"Configuración de red e Internet"**.
> 2. Verás dos adaptadores Ethernet (uno por cada tarjeta de red virtual). Identifica el que corresponde al conmutador interno — normalmente el que no tiene salida a Internet — y haz clic en **"Editar"** junto a "Asignación de IP".
> 3. Cambia "Automático (DHCP)" a **"Manual"**, activa **IPv4** e introduce:
>    - **Dirección IP:** `10.10.10.20`
>    - **Máscara de subred:** `255.255.255.0` (equivalente a `/24`)
>    - **Puerta de enlace:** déjala en blanco (no la necesitas para este adaptador; la salida a Internet la da el otro adaptador, el de `Default Switch`)
>    - **DNS preferido:** `10.10.10.10`
>    - **DNS alternativo:** déjalo vacío en este adaptador
> 4. Pulsa **"Guardar"**.
>
> > [!tip] 💡 Configuración equivalente por PowerShell
> > Si prefieres hacerlo por línea de comandos (como Administrador), identifica primero el índice del adaptador correcto con `Get-NetAdapter` y luego:
> > ```powershell
> > New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 10.10.10.20 -PrefixLength 24
> > Set-DnsClientServerAddress -InterfaceAlias "Ethernet 2" -ServerAddresses 10.10.10.10
> > ```
> > Sustituye `"Ethernet 2"` por el nombre real del adaptador conectado a `vSwitch-BOOCHANLAB` (compruébalo con `Get-NetAdapter`, verás dos adaptadores Ethernet listados).
>
> > [!tip] 💡 ¿Por qué IP fija y no DHCP?
> > El rol AD DS de este proyecto no está configurado con el rol DHCP adicional (ver Fases 1-7). Por eso asignamos la IP manualmente. Si en una fase anterior activaste el rol DHCP en el servidor, puedes usarlo, pero asegúrate de que la IP resultante siga en el rango `10.10.10.0/24` y de fijar el DNS a `10.10.10.10`.
>
> > [!tip] 💡 Verifica que el DNS funciona
> > Abre PowerShell y ejecuta:
> > ```powershell
> > nslookup BOOCHANLAB.LOCAL
> > ```
> > Si devuelve la IP `10.10.10.10`, el DNS está funcionando. Si dice "no se encuentra el servidor" o "tiempo de espera agotado", revisa que el adaptador conectado a `vSwitch-BOOCHANLAB` esté bien configurado (Paso 0.1) y que el servidor esté encendido.

> [!example] Paso 2: Sincronización de Tiempo
> Ejecuta este comando en **PowerShell como Administrador**:
>
> *(Para abrirlo como Administrador: pulsa `Windows + X` → "Terminal de Windows (Administrador)" o busca "PowerShell" en el menú inicio, clic derecho → "Ejecutar como administrador")*
>
> > [!info] 📚 Diccionario de Comandos: Recuerda que también tienes explicados los comandos vitales de Windows (`w32tm`, `nslookup`, `Add-Computer`) en el [[Diccionario_Comandos_Sistema]].
>
> ```powershell
> w32tm /resync /force
> ```
>
> > [!tip] 💡 ¿Qué hace este comando?
> > - **`w32tm`:** Es la herramienta de gestión del tiempo de Windows. El parámetro `/resync /force` obliga al PC a emparejar su reloj con el del Controlador de Dominio inmediatamente, ignorando cualquier restricción.
>
> > [!caution] ⚠️ VMs apagadas o en estado guardado
> > Si dejaste la VM del cliente apagada o con el estado guardado durante días, su reloj interno se habrá quedado "congelado" en el momento de pararla. Al reanudarla, ejecuta este paso sin falta antes de intentar unirte al dominio.

> [!example] Paso 3: Unión al Dominio
> Puedes hacerlo de dos formas equivalentes. Se recomienda la de PowerShell, más rápida y menos propensa a errores de clic:
>
> **Opción A — PowerShell (recomendada):**
> ```powershell
> Add-Computer -DomainName "BOOCHANLAB.LOCAL" -Credential BOOCHANLAB\Administrator -Restart
> ```
> Te pedirá la contraseña del `Administrator` del dominio (`P@ssword2026!`) en una ventana emergente. Al confirmarla, la VM se une al dominio y se reinicia automáticamente.
>
> **Opción B — Interfaz gráfica:**
> 1. Abre **Configuración** (tecla `Windows + I`).
> 2. Ve a **Cuentas** → **Acceso profesional o educativo** → **Conectar** → **"Unir este dispositivo a un dominio local de Active Directory"**.
> 3. Introduce el nombre de dominio: `BOOCHANLAB.LOCAL`
> 4. Introduce credenciales: `Administrator` y `P@ssword2026!`
> 5. Si aparece el mensaje **"Bienvenido al dominio BOOCHANLAB"**, el proceso ha sido correcto.
> 6. **Reinicia el equipo** cuando te lo pida. Este paso es obligatorio.
>
> > [!important] 💡 El reinicio es obligatorio
> > Sin reiniciar, Windows no aplica los cambios del dominio. Al volver a encender el PC, en la pantalla de inicio de sesión verás la opción de iniciar sesión con un usuario del dominio.

> [!example] Paso 4: Primer Inicio de Sesión con Usuario del Dominio
> > [!caution] ⚠️ El servidor debe estar encendido y `vSwitch-BOOCHANLAB` conectado
> > Al iniciar sesión con `BOOCHANLAB\user1`, Windows necesita contactar con el servidor en `10.10.10.10` para validar las credenciales. Comprueba que la VM `WindowsServer` está arrancada y que el adaptador conectado a `vSwitch-BOOCHANLAB` del cliente sigue conectado (icono de red sin aspa roja) antes de introducir el usuario y la contraseña.
>
> En la pantalla de inicio de sesión de Windows, introduce las credenciales del usuario del dominio. Fíjate en el formato correcto:
>
> - **Usuario:** `BOOCHANLAB\user1`  *(el nombre NetBIOS del dominio, una barra invertida `\`, y el nombre de usuario)*
> - **Contraseña:** `P@ssword2026!`
>
> > [!warning] ⚠️ La barra invertida `\`, no la barra normal `/`
> > La barra invertida se escribe con la tecla que tiene el símbolo `\` en tu teclado (normalmente junto al `Intro` o junto al `0`). Si usas la barra normal `/`, no funcionará.

> [!example] Paso 5: Instalación de RSAT (Herramientas de Administración)
> RSAT permite gestionar usuarios y grupos del dominio directamente desde Windows 11, con una interfaz gráfica. Requiere el adaptador conectado a `Default Switch` activo (Paso 0.1) para descargar el paquete desde Internet. Instálalo así:
>
> **Opción A — Características opcionales (gráfico):**
> 1. Ve a **Configuración** → **Aplicaciones** → **Características opcionales**.
> 2. Haz clic en **"Ver características"**.
> 3. Busca `RSAT` en el cuadro de búsqueda.
> 4. Instala **"RSAT: Herramientas de Servicios de dominio de Active Directory y Lightweight Directory"**.
> 5. Pulsa **"Instalar"** y espera a que termine.
>
> **Opción B — PowerShell (como Administrador):**
> ```powershell
> Get-WindowsCapability -Name RSAT.ActiveDirectory* -Online | Add-WindowsCapability -Online
> ```
>
> Una vez instalado, encontrarás las herramientas buscando **"Usuarios y equipos de Active Directory"** en el menú Inicio.

> [!example] Paso 6: Mapeo de Carpetas de Red
> Con el usuario del dominio iniciado, conecta las carpetas del servidor como si fueran discos locales. Abre **PowerShell** o el **Símbolo del sistema** y ejecuta:
> ```cmd
> net use Z: \\WindowsServer.BOOCHANLAB.LOCAL\prueba1 /user:BOOCHANLAB\user1
> ```
>
> > [!tip] 💡 ¿Qué hace este comando?
> > - **`Z:`**: Asigna una letra de unidad libre (como un disco duro más).
> > - **`\\WindowsServer.BOOCHANLAB.LOCAL\prueba1`**: Es la ruta UNC (la dirección de la carpeta en la red). Usamos el nombre del servidor en lugar de la IP para que Windows use Kerberos (el sistema de tickets seguro) en lugar de un protocolo más antiguo y menos fiable (NTLM).
> > - **`/user:BOOCHANLAB\user1`**: Especifica con qué identidad del dominio queremos entrar.

---

### 🚩 Resolución de Problemas y Evaluación

> [!bug] Troubleshooting (¿No puedes unirte?)
> | Problema | Causa Probable | Solución Sugerida |
> | :--- | :--- | :--- |
> | "No se encuentra el dominio". | El adaptador de red no está conectado al conmutador correcto. | Revisa el Paso 0.1: el Adaptador de red 1 debe estar conectado a `vSwitch-BOOCHANLAB`, igual que el servidor. |
> | "No se encuentra el dominio" aunque la red parece bien. | El DNS del cliente apunta al adaptador de `Default Switch` en vez de al servidor. | Comprueba que el DNS preferido del adaptador conectado a `vSwitch-BOOCHANLAB` es `10.10.10.10` (Paso 1). |
> | "Error de relación de confianza". | Desfase horario (Clock Skew) superior a 5 minutos — muy típico tras reanudar una VM apagada varios días. | Ejecuta `w32tm /resync /force` (Paso 2) antes de reintentar. |
> | La unidad `Z:` no aparece al reiniciar. | El mapeo no es persistente. | Añade `/persistent:yes` al final del comando `net use`. |
> | RSAT no se descarga / se queda "buscando actualizaciones". | El adaptador conectado a `Default Switch` no está conectado o no tiene salida a Internet. | Comprueba que el Adaptador de red 2 está conectado en la configuración de la VM y que el host tiene Internet. |
> | Las dos VMs no se ven entre sí aunque ambas tienen un adaptador "interno". | El cliente está conectado a un conmutador distinto (por ejemplo uno creado por error) en lugar de `vSwitch-BOOCHANLAB`. | Corrígelo en Hyper-V Manager → Configuración de la VM → Adaptador de red → Conmutador virtual: selecciona `vSwitch-BOOCHANLAB`, el mismo que usa el servidor. |
> | `Add-Computer` falla con "No se puede contactar con el dominio". | Igual que el primer caso: fallo de conectividad o de DNS hacia `10.10.10.10`. | Verifica primero con `nslookup BOOCHANLAB.LOCAL` y `ping 10.10.10.10` antes de reintentar la unión. |

> [!help] Preguntas Críticas (Autoevaluación)
> 1. ¿Por qué en este proyecto el cliente Windows no necesita el túnel WireGuard para unirse al dominio, a diferencia de BoochanV2/V3?
> 2. ¿Qué sucede técnica y exactamente si hay más de 5 minutos de diferencia horaria entre cliente y servidor?
> 3. ¿Para qué sirven las herramientas **RSAT** en esta infraestructura, y por qué necesitas el adaptador conectado a `Default Switch` para instalarlas?
> 4. ¿Qué riesgo de seguridad existiría si, en lugar de un segundo adaptador conectado a `Default Switch`, hubieras usado un único adaptador de tipo "Externo" (*External Switch*) conectado directamente a la red física del centro?
> 5. 🔬 **Reto práctico:** Con `user1` iniciado en Windows, crea un archivo de texto en la unidad `Z:` (por ejemplo `prueba_user1.txt`). Sin cerrar Windows, entra al servidor por RDP o PowerShell remoto (puedes hacerlo desde el propio host a través del túnel WireGuard) y comprueba el archivo en la ruta compartida `prueba1`. ¿Ves el archivo? ¿Qué usuario y permisos NTFS aparecen como propietario? ¿Coincide con lo que configuraste en la Fase 5?
> 6. 🔬 **Reto práctico:** Con `user1` logueado y la unidad `Z:` mapeada, **desconecta el Adaptador de red 1** (`vSwitch-BOOCHANLAB`) de la VM cliente desde Hyper-V Manager (Configuración de la VM → Adaptador de red 1 → Ninguno, o desmarca la conexión de red en el menú rápido de la VM), sin cerrar sesión de Windows. Intenta abrir un archivo de la unidad `Z:`. ¿Qué error aparece? ¿Qué diferencia hay con lo que le pasaría a un usuario real de empresa cuya "carpeta compartida desaparece" por caerse la VPN?

---

> [!caution] 🛑 Auditoría de Integración (RA.06)
> **Validación:** El alumno debe loguearse con `user1` en la VM de Windows 11 y demostrar que puede crear un archivo en la unidad `Z:` que luego sea visible desde el propio servidor `WindowsServer` en la carpeta compartida `prueba1`. Además, debe demostrar que `user2` (bomberos) no ve la carpeta `prueba3` en el explorador de archivos.

> [!success] 🏁 Punto de Control (Antes de seguir)
> - [ ] ¿Has creado la VM cliente con los dos adaptadores de red correctamente conectados (`vSwitch-BOOCHANLAB` + `Default Switch`)?
> - [ ] ¿Te has podido unir al dominio sin errores de DNS?
> - [ ] ¿La unidad de red `Z:` aparece en el explorador de archivos?
> - [ ] ¿`user1` puede crear archivos en `Z:` y se ven desde el servidor?
> - [ ] ¿`user2` no ve la carpeta `prueba3` al navegar por la red?

---

### ✅ Entregables y cierre

> [!abstract] Qué tienes que tener hecho al acabar esta fase
> | Entregable | Dónde vive | Qué debe contener |
> | :--- | :--- | :--- |
> | **Entrada de apuntes** | `00_Apuntes/Trimestre_N/B3_Windows_Local/v1-1-fase-8-integracion-del-cliente-windows-11.md` | Estructura completa + **respuestas a las Preguntas Críticas y al 🔬 Reto** + **enlace del vídeo** |
> | **Vídeo** | Playlist `B3_Windows_Local` (No listado) | Nombrado `V1.1 · Fase 8 — Integración del Cliente (Windows 11)`, con presentación, identidad y timestamps |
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
