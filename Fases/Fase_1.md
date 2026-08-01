## 🏗️ Fase 1: Infraestructura Virtual Local (Hyper-V)

### Infraestructura de Servidores en tu propio ordenador

> **[Módulo: SOR — Sistemas Operativos en Red]**
> **[U.T. 1, 2 y 3: Instalación de Sistemas Operativos en Red]**
> **[RA.01]** Instala sistemas operativos en red describiendo sus características e interpretando la documentación técnica.
>
> **Profesor:** Pedro Navarro Miralles
> **Correo:** p.navarromiralles2@edu.gva.es
> **Centro:** IES Jorge Juan (ALICANTE)
>
> **⏱️ Tiempo estimado:** ~1,5 - 2,5 horas (descarga de la ISO incluida, teoría + práctica + troubleshooting)
> **Requisitos:** Windows 11 **Pro, Enterprise o Education** en el equipo del aula (Hyper-V **no existe** en Windows 11 Home) · permisos de administrador · virtualización por hardware (VT-x/AMD-V) activada en la BIOS/UEFI · ~6 GB de RAM libres · ~40 GB de disco libres · ISO de Windows Server 2025

---

> [!important] 📹 Obligaciones de grabación (LÉEME — es igual en TODAS las fases)
> Esta práctica se **graba entera con OBS**, de principio a fin. No es un repaso al final: quiero ver **cómo lo haces tú**.
> 1. **Prepárate primero (sin grabar):** comprueba lo necesario, **léete el procedimiento entero** y **crea la entrada de apuntes de esta fase** en Obsidian: fichero `v1-1-fase-1-infraestructura-virtual-local-hyper-v.md` dentro de `00_Apuntes/Trimestre_N/B3_Windows_Local/`, con la estructura de la Fase 0.1 y **vacía**. Rellenarla es cosa tuya, después.
> 2. **Arranca OBS y PRESÉNTATE:** *"Hola, me llamo [Nombre], 2.º SMR, y en este vídeo voy a explicar la Fase 1 de Boochan V1.1 — Infraestructura Virtual Local (Hyper-V)."* Y **muestra algo que demuestre que eres tú** (tu perfil de GitHub, tu Teams o tu correo `@alu.edu.gva.es`). Di qué vas a hacer.
> 3. **Graba TODO el procedimiento**, explicando cada paso en voz alta mientras lo haces.
> 4. **Timestamps SIEMPRE** en la descripción: `00:00 Presentación` + uno por cada paso.
> 5. **Al terminar:** nombra el vídeo `V1.1 · Fase 1 — Infraestructura Virtual Local (Hyper-V)`, súbelo a tu playlist de YouTube **`B3_Windows_Local`** (No listado) y **copia su enlace**.
> 6. **~8-10 min.** Esta fase es más larga que las de prerrequisitos: ve al grano, pero no te saltes pasos. Si se te va mucho, **pártela en dos vídeos** y ponlos los dos en la entrada.
> 7. **El enlace del vídeo va DENTRO de tu entrada de apuntes**, en el apartado `Enlace al vídeo explicativo`. Ahí, no en un papel.
> 8. **La entrega va por la TAREA de Teams.** Abriré una tarea que cubrirá **esta fase y otras**; te llegará notificación con fecha límite.

---

### 🎯 Objetivos de la fase

Al terminar esta fase serás capaz de:

- [ ] Explicar la diferencia entre virtualizar en la nube (BoochanV2/V3) y virtualizar en local con Hyper-V.
- [ ] Comprobar los requisitos de tu equipo (edición de Windows 11 y virtualización por hardware) y activar la característica Hyper-V.
- [ ] Crear una máquina virtual dimensionada de forma realista para un portátil de aula.
- [ ] Configurar **dos conmutadores virtuales (vSwitches)** distintos en Hyper-V y explicar para qué sirve cada uno.
- [ ] Instalar Windows Server 2025 desde cero, incluyendo una **IP estática** en la red interna.
- [ ] Conocer el nombre de dominio (`BOOCHANLAB.LOCAL`) que usará todo el proyecto BoochanV1.1.
- [ ] Verificar que la VM arranca, tiene red y responde a `ping` desde tu propio ordenador (el host).

---

### 🎯 ¿Dónde Estamos?

> [!info] El Punto de Partida
> No vienes de una fase anterior — esta es la base. En BoochanV2 y BoochanV3 alquilabas un servidor en la nube (Azure/AWS). En **BoochanV1.1** vas a construir el mismo servidor, pero **dentro de tu propio ordenador**, usando **Hyper-V**, la tecnología de virtualización que ya trae integrada Windows, para crear "ordenadores dentro del ordenador".

> [!warning] El Problema
> No siempre hay presupuesto (ni conexión a Internet fiable en el aula) para tener una cuenta cloud por alumno. Además, entender cómo funciona la virtualización *local* — la que corre en tu propio hardware — es la base sobre la que luego se entiende la virtualización *en la nube*. Antes de "alquilar" un ordenador virtual a Microsoft o Amazon, tienes que entender cómo se crea uno tú mismo.

> [!success] Objetivo de esta Fase
> Crear una **máquina virtual en Hyper-V** llamada `WindowsServer`, con Windows Server 2025 instalado, con dos conmutadores virtuales (uno para salir a Internet, otro para hablar con la futura VM cliente de Windows 11) y una dirección IP fija en `10.10.10.10`. Este servidor será, en las próximas fases, tu controlador de dominio Active Directory (rol AD DS nativo, sin Samba).

> [!tip] Hoja de Ruta
> 1. Verificar edición de Windows 11 y activar la característica Hyper-V
> 2. Descargar la ISO de evaluación de Windows Server 2025
> 3. Crear el conmutador virtual interno `vSwitch-BOOCHANLAB` y darle IP al host
> 4. Crear la máquina virtual `WindowsServer` con RAM, CPU y disco dimensionados para un portátil de aula
> 5. Conectar los dos conmutadores: `Default Switch` (Internet) + `vSwitch-BOOCHANLAB` (red aislada)
> 6. Instalar Windows Server 2025 desde la ISO, con IP estática `10.10.10.10/24`
> 7. Conocer el nombre de dominio de todo el proyecto: `BOOCHANLAB.LOCAL`
> 8. Verificar que la VM arranca, tiene red, y responde a `ping` desde tu ordenador
>
> **Resultado Final:** Un servidor virtual local con Windows Server 2025, listo, accesible desde tu equipo, y aislado de la red del instituto.
> **Siguiente:** Fase 2 (Purga y Preparación del Entorno) — limpiaremos el servidor de configuración innecesaria y le daremos su identidad de dominio.

---

### 📚 Fundamento Teórico Avanzado

> [!info] ¿Por qué ahora en local, si BoochanV2/V3 usaban la nube?
> En la nube "alquilas" una porción de un superordenador de Microsoft o Amazon. En local, **tú eres el superordenador**: tu portátil ejecuta un motor de virtualización (Hyper-V) que reparte su propia CPU, RAM y disco entre tu sistema operativo normal (el **host**, anfitrión) y uno o varios ordenadores virtuales (los **guest**, invitados). El concepto de "servidor" es exactamente el mismo — solo cambia dónde vive físicamente.

> [!abstract] 1. Hyper-V: ¿Tipo 1 o Tipo 2? El matiz que nadie te cuenta
> Ya conoces el concepto de **Hipervisor** de las fases cloud: el software que reparte los recursos físicos entre varias máquinas virtuales. Existen dos tipos:
> - **Tipo 1 ("bare metal"):** se instala directamente sobre el hardware, sin sistema operativo por debajo. Es lo que usan Azure y AWS en sus centros de datos — máximo rendimiento.
> - **Tipo 2 ("hosted"):** se instala **como un programa más** dentro de un sistema operativo ya existente (Windows, macOS, Linux).
>
> Desde el punto de vista de **cómo lo usas tú**, Hyper-V se comporta como un hipervisor de **Tipo 2**: lo activas como una característica más de tu Windows 11 ya instalado, lo abres desde el menú de inicio (el "Administrador de Hyper-V"), y si desinstalas la característica, tu Windows 11 sigue funcionando con normalidad — exactamente igual que hacíamos con VirtualBox.
>
> > [!tip] 💡 El matiz técnico (curiosidad, no imprescindible para el examen)
> > Internamente, Hyper-V es más sofisticado que un Tipo 2 "puro": cuando lo activas, Windows reorganiza su arranque para que un **hipervisor ligero** se cargue *antes* que el propio núcleo de Windows, y tu Windows 11 pasa a ejecutarse él mismo como una "VM especial" más (la llamada *partición raíz*). Por eso algunos libros de texto lo clasifican como un híbrido Tipo 1/Tipo 2. Para este módulo, y para el uso que le vas a dar, **trátalo como Tipo 2**: lo instalas sobre un sistema operativo ya funcionando, consume recursos de tu equipo mientras la VM está encendida, y convive con el resto de tus programas.

> [!warning] 2. Tu Responsabilidad como "Administrador de tu propio Datacenter"
> En la nube, el proveedor (Azure/AWS) garantiza la electricidad, la refrigeración y que el hardware físico no falle. **En local, ese proveedor eres tú.** Si tu portátil se queda sin batería, se cuelga, o cierras la tapa, tu "datacenter" se apaga por completo. Es una buena lección: entender que detrás de cada nube hay, en el fondo, hardware físico real que alguien mantiene encendido.

> [!important] 3. Dimensionado Realista: Windows Server pesa más que Ubuntu Server
> A diferencia de un servidor cloud dedicado, esta VM va a compartir RAM y CPU con **el resto de programas abiertos en un portátil de aula** (que puede tener solo 8-16 GB de RAM total, usado también por otros alumnos en turnos distintos). Windows Server 2025 con interfaz gráfica (Desktop Experience) necesita bastante más que Ubuntu Server, así que hay que ser realista:
> - Microsoft indica **2 GB de RAM** como mínimo técnico para arrancar, pero eso es solo para que encienda, no para trabajar con soltura instalando roles.
> - Este itinerario instala más adelante el rol **AD DS** (Active Directory Domain Services), que junto con DNS integrado necesita margen de sobra para no ir a trompicones.
> - Es mejor una VM modesta que arranca sin problemas, que una VM "de lujo" que deja el portátil congelado y no puedes ni escribir el siguiente comando.
>
> **Por eso en BoochanV1.1 usamos 4096 MB (4 GB) de RAM desde el principio** — no partimos de 2 GB como en la versión Ubuntu, porque con Windows Server + Desktop Experience esa cifra se queda corta casi de inmediato y tendrías que subirla en la Fase 2 de todos modos.

> [!note] 4. Redes Virtuales de Hyper-V — la parte más nueva para ti
> Hyper-V permite conectar cada tarjeta de red virtual de la VM a distintos **conmutadores virtuales (vSwitches)**. Para este proyecto usamos dos, y es importante que entiendas la diferencia (nadie te lo ha explicado antes, así que vamos con un ejemplo sencillo):
>
> | Tipo de vSwitch | ¿Qué hace? | Analogía |
> | :--- | :--- | :--- |
> | **Externo con NAT — "Default Switch"** | Viene ya creado de fábrica en cualquier Windows 11 con Hyper-V activado. Da salida a Internet a la VM compartiendo la conexión de tu propio ordenador, con NAT y DHCP automáticos (no hay que configurar nada). | Es como si la VM llamara por teléfono desde tu casa usando tu línea: puede llamar hacia fuera, pero nadie puede llamarla directamente a ella. |
> | **Interno (Internal)** | Crea una red privada **entre tu ordenador (host) y las VMs conectadas a ese mismo conmutador**, totalmente aislada de Internet y de la red del instituto. Windows crea automáticamente en el host un adaptador de red nuevo (`vEthernet (nombre-del-switch)`) que representa la "pata" del host en esa red. | Es como tender un cable de red solo entre tu ordenador y tus máquinas virtuales, dentro de una habitación cerrada con llave: nadie del pasillo (la red del instituto) puede entrar, pero todos los que están dentro de la habitación (tu PC + tus VMs) se ven perfectamente. |
> | *(Existe también "Privado"* | *conecta solo VMs entre sí, sin que el host participe. No lo usamos aquí porque más adelante necesitamos que tu propio ordenador pueda hacer ping al servidor.)* | *(Sería como un cable que conecta dos máquinas invitadas, pero desconectado del ordenador anfitrión.)* |
>
> **Diferencia importante con VirtualBox:** un conmutador **Interno** de Hyper-V **no trae servidor DHCP propio** (a diferencia de la red "Solo Anfitrión" de VirtualBox, que sí lo traía activado por defecto y había que desactivarlo). Aquí no hace falta desactivar nada — simplemente asignaremos las IPs a mano, tanto en el host como en el servidor.
>
> **Por qué usamos las dos a la vez:** la VM necesita **ambos** conmutadores simultáneamente. El `Default Switch` le da Internet (para activar Windows, descargar actualizaciones...). El interno `vSwitch-BOOCHANLAB` le da una red privada y estable donde, más adelante, también conectarás la VM cliente de Windows 11 — así servidor y cliente se ven entre sí, sin exponer nada a la red Wi-Fi del instituto.

> [!important] 5. ¿Por qué un dominio `.LOCAL` y no un dominio real de Internet?
> En BoochanV2/V3 usabais un dominio real (`BOOCHAN.SPACE`) porque el servidor tenía IP pública y, en teoría, podría ser accedido desde Internet. Aquí no: tu servidor **vive dentro de tu portátil**, en una red privada e invisible desde fuera. Un dominio de Active Directory privado **no necesita ser resoluble en Internet** — de hecho, usar terminaciones reservadas como `.LOCAL` es una práctica estándar en redes internas de empresa, precisamente para dejar claro que ese nombre nunca debe salir a Internet ni intentar registrarse como dominio público. Por eso, en todo el itinerario BoochanV1.1 usaremos:
> - **Nombre NetBIOS:** `BOOCHANLAB`
> - **Realm (dominio completo):** `BOOCHANLAB.LOCAL`
>
> Guarda estos dos nombres — los usarán todas las fases siguientes, especialmente la fase de aprovisionamiento del dominio con el rol AD DS.

> [!important] 6. Windows Server 2025: ¿Desktop Experience o Server Core?
> Al instalar Windows Server 2025, el asistente te pregunta si quieres la versión **con interfaz gráfica (Desktop Experience)** o la versión **Server Core** (sin escritorio, solo línea de comandos y PowerShell, como si fuera "el Ubuntu Server de Windows").
>
> Server Core es la opción que usan la mayoría de administradores profesionales en producción, porque consume menos recursos y tiene menos superficie de ataque. **Pero en BoochanV1.1 vamos a instalar Desktop Experience**, y hay una razón pedagógica clara: es tu primera vez administrando Active Directory de forma nativa (sin Samba de por medio), y necesitas poder abrir herramientas gráficas como `Administrador del servidor`, `Usuarios y equipos de Active Directory` o el `Administrador de DNS` para **ver** la estructura del dominio mientras aprendes, no solo intuirla desde una consola en negro. Una vez domines los conceptos con la interfaz gráfica, en un curso más avanzado (o por tu cuenta) tendría mucho sentido repetir el itinerario en Server Core.

### 📖 Diccionario de Conceptos Clave

> [!quote] Terminología Profesional Hyper-V
> - **Hipervisor:** Software de virtualización que reparte los recursos físicos (CPU, RAM, disco) entre varias máquinas virtuales. Hyper-V se activa como una característica de Windows.
> - **Host:** Tu ordenador físico, el que ejecuta Windows 11 con Hyper-V activado.
> - **Guest (invitado):** La máquina virtual que corre dentro de Hyper-V (en este caso, Windows Server 2025).
> - **ISO:** Un archivo que contiene una copia exacta de un disco de instalación (como un DVD, pero en un solo archivo). Se usa como "DVD virtual" en la unidad óptica virtual de la VM.
> - **VHDX (Virtual Hard Disk v2):** El formato de disco duro virtual propio de Hyper-V — un archivo en tu disco que la VM ve como si fuera un disco duro físico. Sustituye al antiguo VHD y admite discos de mayor tamaño.
> - **Disco de expansión dinámica:** El fichero del disco virtual empieza pequeño y **crece según se necesita**, hasta un máximo fijado. Así no reservas de golpe todo el espacio si aún no lo usas.
> - **Conmutador Virtual (vSwitch):** El equivalente en Hyper-V a un "switch de red" físico, pero virtual — conecta las tarjetas de red de las VMs (y opcionalmente del host) entre sí y/o con el mundo exterior.
> - **Default Switch:** El conmutador externo que Hyper-V crea automáticamente al activarse, con NAT y DHCP ya configurados para dar Internet a las VMs sin tocar nada.
> - **Conmutador Interno (Internal Switch):** Un conmutador virtual que conecta al host con las VMs en una red privada, sin salida a Internet ni a la red física del instituto.
> - **NetBIOS / Realm:** El "nombre corto" (NetBIOS, máx. 15 caracteres, en mayúsculas) y el "nombre completo" (Realm, tipo dominio de Internet) que identifican a un dominio Active Directory.
> - **AD DS (Active Directory Domain Services):** El rol nativo de Windows Server que convierte al servidor en un controlador de dominio. Es el equivalente "de casa" a lo que en BoochanV1 (Ubuntu) hacía Samba AD DC de forma no nativa.

---

### 🛠️ Procedimiento Práctico (BoochanV1.1)

> [!danger] ⚠️ LÉEME ANTES DE EMPEZAR: requisitos bloqueantes
> - **Windows 11 Home NO sirve.** Hyper-V solo está disponible en Windows 11 **Pro, Enterprise o Education**. Si tu equipo del aula tiene Home, esta práctica **no es viable en ese equipo** — avisa al profesor.
> - Activar Hyper-V requiere **permisos de administrador** del sistema operativo y provoca un **reinicio** del equipo.
> - El equipo necesita tener la **virtualización por hardware (VT-x en Intel, AMD-V en AMD)** activada en la BIOS/UEFI. En equipos de aula gestionados centralizadamente, esto a veces está bloqueado — si Hyper-V no se activa o la VM no arranca, es la primera sospechosa.
> - **Si Hyper-V ya está activado** en el equipo (pregunta al profesor o comprueba si aparece "Administrador de Hyper-V" en el menú de inicio): perfecto, salta directamente al Paso 2.
> - **Si no tienes permisos de administrador y Hyper-V no está activado:** no intentes saltarte los permisos. La solución pasa por que el departamento de informática del centro lo active de antemano en las imágenes de los equipos del aula, o que se use un equipo personal con permisos completos.

> [!example] 🎬 Antes de empezar (todavía SIN grabar, y luego arranca)
> Ya conoces el método desde los prerrequisitos, así que va solo el recordatorio:
> 1. **Crea la entrada de apuntes** de esta fase (`v1-1-fase-1-infraestructura-virtual-local-hyper-v.md`) con su estructura, vacía.
> 2. **Léete los 10 pasos** del procedimiento enteros, para no atascarte a mitad del vídeo.
> 3. Ten **OBS** listo y comprueba **pantalla y micrófono**.
>
> Cuando lo tengas: **arranca la grabación, preséntate y muestra tu identidad**. A partir de ahí, **todo queda grabado** — incluido cualquier paso previo de preparación que venga a continuación.

> [!example] Paso 1: Activar la característica Hyper-V (solo si NO está ya activada)
> 1. Comprueba primero que tu Windows 11 es **Pro, Enterprise o Education**: `Configuración → Sistema → Acerca de` → mira el apartado "Especificaciones de Windows".
> 2. Abre **`Panel de control → Programas → Activar o desactivar las características de Windows`** (o busca "Activar características de Windows" en el menú Inicio).
> 3. Marca la casilla **`Hyper-V`** (con todas sus subcasillas: Herramientas de administración de Hyper-V y Plataforma de Hyper-V).
> 4. Pulsa `Aceptar` y espera a que Windows aplique los cambios.
> 5. **Reinicia el equipo** cuando te lo pida — es obligatorio, Hyper-V no queda activo hasta el reinicio.
> 6. Tras reiniciar, busca en el menú Inicio **`Administrador de Hyper-V`** y ábrelo. Si ves la consola con tu equipo listado en el panel izquierdo, la activación ha ido bien.
>
> > [!tip] 💡 Alternativa por PowerShell (como administrador)
> > Si lo prefieres, puedes activar Hyper-V con una sola línea, ejecutada en PowerShell **como administrador**:
> > ```powershell
> > Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
> > ```
> > También pedirá reiniciar el equipo al finalizar.

> [!example] Paso 2: Descarga de la ISO de Windows Server 2025
> 1. Entra en el **Centro de evaluación de Microsoft** (`microsoft.com/es-es/evalcenter`) y busca **Windows Server 2025**.
> 2. Descarga la **ISO de evaluación (180 días)** en español — es totalmente funcional y suficiente para todo el itinerario BoochanV1.1.
> 3. Guarda el archivo `.iso` descargado en una carpeta que recuerdes (por ejemplo, `Descargas` o una carpeta específica del proyecto). Pesa varios GB — la descarga puede tardar según la conexión del aula.
>
> > [!warning] ⚠️ No confundas Windows Server con Windows 11
> > Asegúrate de que el nombre del archivo contiene "Server" y "2025". No descargues por error una ISO de Windows 11 (esa es para la futura VM cliente, en una fase posterior).

> [!example] Paso 3: Crear el conmutador virtual interno `vSwitch-BOOCHANLAB`
> Antes de crear la VM, prepara la red interna. Abre **`Administrador de Hyper-V`**:
> 1. En el panel derecho, pulsa **`Administrador de conmutadores virtuales...`**.
> 2. Selecciona el tipo **`Interno` (Internal)** y pulsa **`Crear conmutador virtual`**.
> 3. Ponle el nombre **EXACTO** `vSwitch-BOOCHANLAB` (mayúsculas y minúsculas tal cual — todas las fases siguientes y la VM cliente usarán este mismo nombre, un error de tecleo aquí rompe la coherencia del proyecto).
> 4. Pulsa `Aplicar` y `Aceptar`.
>
> > [!warning] ⚠️ Asigna IP fija al adaptador que aparece en tu host
> > Al crear el conmutador interno, Windows crea automáticamente en **tu propio ordenador (host)** un adaptador de red nuevo llamado `vEthernet (vSwitch-BOOCHANLAB)`. A diferencia de VirtualBox, este conmutador **no trae DHCP propio**, así que hay que asignarle una IP fija a mano:
> >
> > **Opción A — Panel de Control:**
> > 1. `Panel de control → Redes e Internet → Centro de redes y recursos compartidos → Cambiar configuración del adaptador`.
> > 2. Localiza `vEthernet (vSwitch-BOOCHANLAB)`, clic derecho → `Propiedades` → `Protocolo de Internet versión 4 (TCP/IPv4)` → `Propiedades`.
> > 3. Configura IP manual: **Dirección IP:** `10.10.10.1` · **Máscara de subred:** `255.255.255.0` · deja la puerta de enlace y el DNS en blanco.
> >
> > **Opción B — PowerShell (como administrador), más rápida:**
> > ```powershell
> > New-NetIPAddress -InterfaceAlias "vEthernet (vSwitch-BOOCHANLAB)" -IPAddress 10.10.10.1 -PrefixLength 24
> > ```
> >
> > Con esto, `10.10.10.1` pasa a ser la IP de tu propio ordenador (el host) dentro de esa red privada — la usarás al final para hacer ping al servidor.

> [!example] Paso 4: Creación de la Máquina Virtual `WindowsServer`
> En `Administrador de Hyper-V`, con tu equipo seleccionado en el panel izquierdo:
> 1. Panel derecho → **`Nuevo → Máquina virtual...`** → se abre el asistente.
> 2. Rellena el asistente con estos valores:
>
> | Campo | Valor | Por qué |
> | :--- | :--- | :--- |
> | **Nombre** | `WindowsServer` | Coherencia con el resto de fases y con V2/V3 |
> | **Ubicación** | La que sugiera Hyper-V por defecto (o una carpeta con espacio libre) | Evita problemas de rutas con espacios o discos llenos |
> | **Generación** | `Generación 2` | Compatible con arranque UEFI, requisito de Windows Server 2025 |
> | **Memoria de inicio (RAM)** | `4096 MB` (4 GB), **desmarcando** "Usar memoria dinámica" en este momento inicial | Ver nota de dimensionado abajo |
> | **Configuración de red** | Déjalo en `No conectado` por ahora (lo conectaremos manualmente en el Paso 5, mejor con la VM apagada) | Evita errores en el asistente rápido |
> | **Disco duro virtual** | Crear uno nuevo, `64 GB`, formato **VHDX**, **de expansión dinámica** | 64 GB da margen para el sistema, el rol AD DS, DNS y los ficheros de prácticas, sin reservar de golpe espacio que no se usa |
> | **Opciones de instalación** | `Instalar un sistema operativo desde un archivo de imagen de arranque` → selecciona el `.iso` descargado en el Paso 2 | Permite el arranque asistido del instalador de Windows Server |
>
> 3. Antes de finalizar, revisa el resumen y pulsa **`Finalizar`**.
> 4. Con la VM ya creada pero **apagada**, entra en sus **`Configuración`** → **`Procesador`** y ajusta:
>
> | Campo | Valor | Por qué |
> | :--- | :--- | :--- |
> | **Número de procesadores virtuales** | `2 vCPU` | Suficiente para instalación y prácticas de AD DS; no bloquea al host |
>
> > [!important] 💡 Nota de dimensionado: por qué 4 GB de RAM y 64 GB de disco, y no menos
> > A diferencia de BoochanV1 (Ubuntu, que empezaba con 2 GB), aquí partimos de **4096 MB** desde el primer momento porque Windows Server 2025 con Desktop Experience, más el rol AD DS que instalarás en una fase posterior, se queda corto de forma casi inmediata con menos memoria — te ahorras tener que subirla a mitad de itinerario. El disco de **64 GB** también es mayor que en la versión Ubuntu (que usaba 20 GB): la propia instalación de Windows Server con interfaz gráfica ocupa bastante más que un Ubuntu Server headless, y hay que dejar margen para actualizaciones y roles.
> > Si tu equipo del aula tiene 8 GB de RAM totales o menos, cierra el resto de aplicaciones (navegador, editor...) antes de encender esta VM — 4 GB dedicados a la VM más el propio Windows 11 del host puede ir muy justo en un equipo de 8 GB.
> > Podrás ajustar la RAM más adelante apagando la VM y editando `Configuración → Memoria` — Hyper-V, igual que VirtualBox, no permite cambiar la memoria de inicio con la VM encendida (salvo que actives memoria dinámica, algo que no usamos en este itinerario para mantener el comportamiento predecible).

> [!example] Paso 5: Configuración de Red — dos conmutadores virtuales
> Con la VM `WindowsServer` creada pero **aún apagada**, entra en sus **`Configuración`**:
>
> 1. En el panel izquierdo verás un **`Adaptador de red`** ya creado por el asistente (el que dejamos en "No conectado" en el Paso 4). Selecciónalo y en **`Conmutador virtual`**, elige **`Default Switch`**. Pulsa `Aplicar`.
> 2. Pulsa **`Agregar hardware`** en la parte superior del panel izquierdo → selecciona **`Adaptador de red`** → **`Agregar`**.
> 3. En este segundo adaptador, en **`Conmutador virtual`**, elige el que creaste en el Paso 3: **`vSwitch-BOOCHANLAB`**. Pulsa `Aplicar` y `Aceptar`.
>
> Resultado: la VM tendrá **dos adaptadores de red**, uno colgado del `Default Switch` (Internet, DHCP automático) y otro colgado de `vSwitch-BOOCHANLAB` (red interna aislada, donde configurarás la IP fija durante la instalación).
>
> > [!tip] 💡 ¿Por qué no hace falta desactivar ningún DHCP aquí?
> > En VirtualBox había que acordarse de desactivar el DHCP de la red Solo-Anfitrión para poner la IP a mano sin sorpresas. En Hyper-V, un conmutador **Interno** nunca trae DHCP propio — así que no hay nada que desactivar, simplemente configurarás la IP estática desde dentro de Windows Server en el Paso 6.

> [!example] Paso 6: Instalación de Windows Server 2025 desde la ISO
> Enciende la VM (`Iniciar`) y abre su ventana de **`Conectar`**. Hyper-V arrancará el instalador desde la ISO.
>
> 1. **Idioma y formato:** elige `Español (España)` y el diseño de teclado `Español`.
> 2. Pulsa **`Instalar ahora`**.
> 3. **Selección del sistema operativo — aquí está una decisión importante:**
>    - Elige la imagen **`Windows Server 2025 Standard (Desktop Experience)`**.
>    - No elijas la versión sin "(Desktop Experience)" — esa sería Server Core, que en este itinerario dejamos para más adelante (ver el apartado teórico "Desktop Experience o Server Core" más arriba).
> 4. Acepta los términos de licencia.
> 5. **Tipo de instalación:** `Personalizada: instalar solo Windows (avanzado)`.
> 6. **Particiones:** selecciona el disco virtual de 64 GB (aparecerá como espacio sin asignar) y pulsa `Siguiente` — el instalador crea las particiones necesarias automáticamente.
> 7. Espera a que termine la instalación y la VM se reinicie sola una o varias veces.
> 8. **Contraseña de administrador:** al primer arranque, Windows te pedirá definir la contraseña de la cuenta `Administrador`. Elige una segura y **anótala** — la necesitarás en cada práctica.
> 9. Inicia sesión con `Administrador` y la contraseña que acabas de definir.
>
> > [!tip] 💡 Windows Server activará "temporalmente" solo
> > Al usar la ISO de evaluación, Windows Server queda activo en modo evaluación durante 180 días — más que suficiente para todo el curso. No hace falta introducir ninguna clave de producto durante la instalación (pulsa "No tengo clave de producto" si te la pide).

> [!example] Paso 7: Configuración de la red interna — IP estática `10.10.10.10`
> Ya dentro de Windows Server (Escritorio → `Administrador del servidor` se abre solo):
>
> 1. Abre **`Panel de control → Redes e Internet → Centro de redes y recursos compartidos → Cambiar configuración del adaptador`**.
> 2. Verás dos adaptadores de red (uno para cada conmutador que conectaste en el Paso 5). Identifica cuál es cuál: el que tiene IP automática ya asignada (algo tipo `172.x.x.x`) es el del `Default Switch` (Internet) — **no lo toques**. El otro, sin IP o con una IP de enlace local (`169.254.x.x`), es el de `vSwitch-BOOCHANLAB`.
> 3. Clic derecho sobre el adaptador de `vSwitch-BOOCHANLAB` → `Propiedades` → `Protocolo de Internet versión 4 (TCP/IPv4)` → `Propiedades`.
> 4. Configura manualmente:
>    - **Dirección IP:** `10.10.10.10`
>    - **Máscara de subred:** `255.255.255.0`
>    - **Puerta de enlace predeterminada:** déjalo **en blanco** (esta tarjeta no da salida a Internet, para eso ya está el `Default Switch`).
>    - **Servidor DNS preferido:** déjalo en blanco por ahora (se configurará más adelante al instalar el propio DNS del dominio con el rol AD DS).
> 5. Pulsa `Aceptar` en ambas ventanas.
>
> > [!tip] 💡 También puedes hacerlo por PowerShell
> > Si prefieres la línea de comandos (abre `PowerShell como administrador` dentro de la VM), identifica primero el índice del adaptador correcto con `Get-NetAdapter`, y luego:
> > ```powershell
> > New-NetIPAddress -InterfaceAlias "Ethernet 2" -IPAddress 10.10.10.10 -PrefixLength 24
> > ```
> > (Sustituye `"Ethernet 2"` por el nombre real que veas en `Get-NetAdapter` para el adaptador conectado a `vSwitch-BOOCHANLAB`.)

> [!example] Paso 8: El dominio de todo el proyecto — `BOOCHANLAB.LOCAL`
> No hace falta ejecutar ningún comando todavía: esta es solo información que debes **anotar y recordar**, porque la usarás en la Fase 2 y sobre todo al aprovisionar el rol AD DS.
>
> | Concepto | Valor en BoochanV1.1 |
> | :--- | :--- |
> | **Nombre NetBIOS** | `BOOCHANLAB` |
> | **Realm (dominio completo)** | `BOOCHANLAB.LOCAL` |
> | **Nombre de la VM servidor** | `WindowsServer` |
> | **Conmutador virtual interno** | `vSwitch-BOOCHANLAB` |
> | **IP del servidor (red interna)** | `10.10.10.10` |
> | **IP de tu host en esa red** | `10.10.10.1` |
> | **Rango reservado para la futura VM cliente Windows 11** | `10.10.10.20` (se confirmará en la fase correspondiente) |
>
> Recuerda por qué usamos `.LOCAL`: es una zona reservada para redes privadas que nunca debe intentar resolverse en Internet — perfecta para un laboratorio que vive dentro de tu propio ordenador.

> [!example] Paso 9: Verificación Final de la Fase
> Con Windows Server ya instalado y con sesión iniciada:
>
> 1. **Comprueba las dos tarjetas de red.** Abre PowerShell y ejecuta:
>    ```powershell
>    ipconfig
>    ```
>    Deberías ver (al menos) dos adaptadores Ethernet con IP: uno con una IP tipo `172.x.x.x` (el del `Default Switch`) y otro con la IP fija que configuraste, `10.10.10.10` (el de `vSwitch-BOOCHANLAB`).
> 2. **Comprueba la salida a Internet** (usa el adaptador del `Default Switch`):
>    ```powershell
>    ping google.com
>    ```
>    Deberías recibir respuestas sin pérdida de paquetes.
> 3. **Desde tu propio ordenador (el host, fuera de la VM)**, abre PowerShell o `cmd` y haz ping a la IP fija del servidor:
>    ```powershell
>    ping 10.10.10.10
>    ```
>    Deberías recibir respuesta. Esto confirma que el conmutador interno funciona: tu ordenador y la VM se ven entre sí, de forma aislada de la red del instituto.
>
> > [!success] ✅ Si los tres pings responden, la Fase 1 está completa
> > VM arrancada + IP correcta en las dos tarjetas + salida a Internet + ping desde el host. Ya tienes la base sobre la que se construirá el resto del proyecto BoochanV1.1.

---

> [!example] 🔌 Paso 10 — EJERCICIO DE VERIFICACIÓN: comprueba tu red desde fuera
> Hasta aquí has configurado la red **y has confiado en que el panel dice la verdad**. Ahora vas a comprobarlo con fuentes **externas e independientes**, que es como se hace de verdad.
>
> > [!info] ¿Qué es una API y por qué la usa un administrador?
> > Una **API** es una web hecha para que la consulte un programa en vez de una persona: en vez de devolverte una página con colores, te devuelve **datos limpios** en formato JSON.
> >
> > ¿Y para qué la quiere un administrador de sistemas? Para **comprobar desde fuera lo que desde dentro no puede ver**. Tu servidor te dirá siempre lo que él cree de sí mismo; un servicio externo te dice **lo que se ve realmente**. Y esa diferencia, cuando aparece, es justo donde está el problema que llevas dos horas buscando.
> >
> > Se consultan con **`curl`**, que ya has usado y que viene instalado en todas partes. Sin programar y sin instalar nada.
>
> **a) Verifica tu cálculo de subred.** Tu red es **`10.10.10.0/24`** (la red interna de Hyper-V que has creado).
> Primero, **a mano y sin ayuda**, escribe en tu entrada de apuntes: máscara decimal, dirección de red, broadcast, número de hosts asignables, primero y último.
> Ahora compruébalo:
> ```bash
> curl "https://networkcalc.com/api/ip/10.10.10.0/24"
> ```
> Si no coincide, **no borres tu respuesta**: déjala y explica en el vídeo dónde te equivocaste. Eso enseña más que acertar.
>
> **b) La IP pública: aquí cae el NAT.** Desde **dentro de la VM**:
> ```bash
> curl "https://api.ipify.org?format=json"
> ```
> Y ahora lo mismo **desde tu ordenador anfitrión**, en otra terminal.
>
> > [!danger] 🤔 Para y explícalo antes de seguir
> > **Sale la MISMA IP en los dos sitios.** Tu VM y tu ordenador comparten la salida a Internet.
> > ¿Por qué? Porque el adaptador **NAT** que configuraste en el Paso 4 hace exactamente eso: la VM sale **disfrazada de tu ordenador**. Para Internet, tu servidor no existe como máquina independiente.
> > **Dilo en voz alta:** ¿podría alguien de fuera conectarse a tu servidor con esa IP? ¿Por qué no?
>
> > [!question] Lo que va a tu entrada de apuntes
> > 1. ¿Coincidió tu cálculo de subred con el de la API? Si no, ¿en qué fallaste?
> > 2. ¿Cuál es la IP privada de tu servidor y cuál la pública? ¿Por qué no son la misma?
> > 3. ¿Por qué una comprobación hecha **desde el propio servidor** vale menos que una hecha desde fuera?
>
> > [!note] 📌 Para saber más
> > La teoría completa de esto está en la práctica **B1.9b — Verificar tu red con APIs públicas** del Bloque 1. Aquí lo aplicas a tu servidor de verdad.
> > Esto explica por qué en las versiones **en la nube** (V2 y V3) las cosas cambian: allí el servidor **sí** tiene IP pública propia y **sí** se puede alcanzar desde fuera. Con eso vienen las ventajas… y los problemas de seguridad.

---

### 🚩 Resolución de Problemas y Evaluación

> [!bug] Tabla de Troubleshooting (¿Algo no funciona?)
> | Problema | Causa Probable | Solución Sugerida |
> | :--- | :--- | :--- |
> | No aparece la casilla "Hyper-V" en "Activar o desactivar características de Windows". | El equipo tiene Windows 11 **Home**, edición que no incluye Hyper-V. | No hay forma soportada de activarlo en Home. Necesitas un equipo con Pro/Enterprise/Education, o consultar con el profesor sobre actualización de edición. |
> | Al crear la VM o encenderla, Hyper-V muestra un error relacionado con virtualización no disponible. | La virtualización por hardware (VT-x/AMD-V) está desactivada en la BIOS/UEFI del equipo. | Consulta con el profesor si la BIOS del equipo tiene la virtualización activada — en equipos de aula puede estar bloqueada por gestión centralizada. |
> | El instalador de Windows Server no arranca desde la ISO. | La imagen ISO no se seleccionó correctamente en `Opciones de instalación`, o la VM se creó como Generación 1 en vez de Generación 2. | Revisa la unidad de DVD virtual en `Configuración → Unidad de DVD` de la VM. Si la VM es Generación 1, es más sencillo borrarla y volver a crearla como Generación 2 desde el Paso 4. |
> | No puedo hacer ping a `10.10.10.10` desde mi ordenador. | El conmutador interno no se creó bien, la IP del host no se asignó, o el Firewall de Windows bloquea el ICMP entrante. | Repasa el Paso 3: comprueba con `ipconfig` en el host que el adaptador `vEthernet (vSwitch-BOOCHANLAB)` tiene la IP `10.10.10.1`. Si el ping sigue sin responder, revisa el Firewall de Windows Defender (puede bloquear "Solicitud de eco ICMPv4" entrante por defecto en el perfil de red activo). |
> | La VM no tiene Internet (`ping google.com` falla) pero sí tiene la IP `10.10.10.10`. | El problema está en el adaptador conectado al `Default Switch`, no en el de `vSwitch-BOOCHANLAB`. | Comprueba en `Configuración de la VM → Adaptador de red` que el primer adaptador está conectado a `Default Switch`. Si el `Default Switch` no aparece en la lista, reinicia el servicio de Hyper-V en el host o reinicia el equipo. |
> | Hyper-V va muy lento / el portátil se congela. | RAM insuficiente en el host, o demasiados programas abiertos a la vez que la VM. | Cierra aplicaciones innecesarias del anfitrión antes de encender la VM. Si el problema persiste, revisa que no hayas asignado más RAM de la recomendada (4096 MB) en el Paso 4. |
> | Durante la instalación solo aparece la opción sin "(Desktop Experience)". | Se descargó por error una ISO distinta a la esperada, o se seleccionó mal la imagen. | Vuelve al Paso 2 y confirma que la ISO descargada es la de evaluación oficial de Windows Server 2025 desde el Centro de evaluación de Microsoft. |

> [!help] Preguntas Críticas (Autoevaluación del alumno)
> 1. ¿Por qué en este manual se trata Hyper-V como un hipervisor de "Tipo 2" aunque técnicamente sea más sofisticado que eso?
> 2. ¿Por qué la VM `WindowsServer` necesita dos adaptadores de red en lugar de uno solo?
> 3. Si conectaras el segundo adaptador a un conmutador de tipo "Privado" en lugar de "Interno", ¿podrías seguir haciendo `ping` desde tu ordenador a la VM? Razona la respuesta.
> 4. ¿Por qué el dominio del proyecto termina en `.LOCAL` y no en un dominio real como `.COM` o `.ES`?
> 5. ¿Por qué en este itinerario se ha elegido instalar Windows Server 2025 con Desktop Experience en vez de Server Core, sabiendo que en producción se suele preferir Server Core?
> 6. 🔬 **Reto práctico:** Apaga la VM, entra en `Configuración → Memoria` y comprueba cuánta RAM tiene asignada ahora mismo. Súbela a 6144 MB, enciende la VM y abre el `Administrador de tareas → Rendimiento → Memoria`. Compara el resultado con el que tenías antes. Vuelve a bajarla a 4096 MB para las próximas fases.

---

### ✅ Checklist Final de la Fase 1

- [ ] Windows 11 del equipo confirmado como Pro, Enterprise o Education (no Home).
- [ ] Característica Hyper-V activada (o verificada ya activa) y equipo reiniciado.
- [ ] ISO de evaluación de Windows Server 2025 descargada.
- [ ] Conmutador virtual interno `vSwitch-BOOCHANLAB` creado.
- [ ] IP `10.10.10.1/24` asignada al adaptador `vEthernet (vSwitch-BOOCHANLAB)` en el host.
- [ ] VM `WindowsServer` creada (Generación 2), 4096 MB RAM, 2 vCPU, disco de 64 GB (VHDX, expansión dinámica).
- [ ] Adaptador 1 de la VM conectado a `Default Switch` (Internet).
- [ ] Adaptador 2 de la VM conectado a `vSwitch-BOOCHANLAB` (red interna).
- [ ] Windows Server 2025 Standard (Desktop Experience) instalado.
- [ ] IP estática `10.10.10.10/24` configurada en el adaptador de `vSwitch-BOOCHANLAB` dentro de la VM.
- [ ] Nombre NetBIOS (`BOOCHANLAB`) y Realm (`BOOCHANLAB.LOCAL`) anotados para las próximas fases.
- [ ] `ping google.com` funciona desde dentro de la VM.
- [ ] `ping 10.10.10.10` funciona desde tu ordenador (host).

> **Siguiente paso:** Fase 2 — Purga y Preparación del Entorno, donde revisaremos la configuración inicial de Windows Server (nombre de host, actualizaciones, roles innecesarios) y prepararemos el terreno para el rol AD DS.

---

### ✅ Entregables y cierre

> [!abstract] Qué tienes que tener hecho al acabar esta fase
> | Entregable | Dónde vive | Qué debe contener |
> | :--- | :--- | :--- |
> | **Entrada de apuntes** | `00_Apuntes/Trimestre_N/B3_Windows_Local/v1-1-fase-1-infraestructura-virtual-local-hyper-v.md` | Estructura completa + **respuestas a las Preguntas Críticas y al 🔬 Reto** + **enlace del vídeo** |
> | **Vídeo** | Playlist `B3_Windows_Local` (No listado) | Nombrado `V1.1 · Fase 1 — Infraestructura Virtual Local (Hyper-V)`, con presentación, identidad y timestamps |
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
