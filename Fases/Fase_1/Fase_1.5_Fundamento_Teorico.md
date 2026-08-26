## Fase 1 · Apartado 5 — 📚 Fundamento teórico

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Infraestructura Virtual Local (Hyper-V)**
> 🧭 Índice de la fase: [[Fase_1]]
>
> **📍 Cuándo se lee:** **Antes de teclear.** Los conceptos que necesitas.

---

> [!info] ¿Por qué ahora en local, si Bloque 4 (Azure y AWS) usaban la nube?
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
> **Por eso en Bloque 3 (Windows en local) usamos 4096 MB (4 GB) de RAM desde el principio** — no partimos de 2 GB como en la versión Ubuntu, porque con Windows Server + Desktop Experience esa cifra se queda corta casi de inmediato y tendrías que subirla en la Fase 2 de todos modos.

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
> En Bloque 4 (Azure y AWS) usabais un dominio real (`BOOCHAN.SPACE`) porque el servidor tenía IP pública y, en teoría, podría ser accedido desde Internet. Aquí no: tu servidor **vive dentro de tu portátil**, en una red privada e invisible desde fuera. Un dominio de Active Directory privado **no necesita ser resoluble en Internet** — de hecho, usar terminaciones reservadas como `.LOCAL` es una práctica estándar en redes internas de empresa, precisamente para dejar claro que ese nombre nunca debe salir a Internet ni intentar registrarse como dominio público. Por eso, en todo el itinerario Bloque 3 (Windows en local) usaremos:
> - **Nombre NetBIOS:** `BOOCHANLAB`
> - **Realm (dominio completo):** `BOOCHANLAB.LOCAL`
>
> Guarda estos dos nombres — los usarán todas las fases siguientes, especialmente la fase de aprovisionamiento del dominio con el rol AD DS.

> [!important] 6. Windows Server 2025: ¿Desktop Experience o Server Core?
> Al instalar Windows Server 2025, el asistente te pregunta si quieres la versión **con interfaz gráfica (Desktop Experience)** o la versión **Server Core** (sin escritorio, solo línea de comandos y PowerShell, como si fuera "el Ubuntu Server de Windows").
>
> Server Core es la opción que usan la mayoría de administradores profesionales en producción, porque consume menos recursos y tiene menos superficie de ataque. **Pero en Bloque 3 (Windows en local) vamos a instalar Desktop Experience**, y hay una razón pedagógica clara: es tu primera vez administrando Active Directory de forma nativa (sin Samba de por medio), y necesitas poder abrir herramientas gráficas como `Administrador del servidor`, `Usuarios y equipos de Active Directory` o el `Administrador de DNS` para **ver** la estructura del dominio mientras aprendes, no solo intuirla desde una consola en negro. Una vez domines los conceptos con la interfaz gráfica, en un curso más avanzado (o por tu cuenta) tendría mucho sentido repetir el itinerario en Server Core.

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
> - **AD DS (Active Directory Domain Services):** El rol nativo de Windows Server que convierte al servidor en un controlador de dominio. Es el equivalente "de casa" a lo que en Bloque 2 (Ubuntu en local) (Ubuntu) hacía Samba AD DC de forma no nativa.

---

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_1.4_Donde_Estamos]] | [[Fase_1]] | [[Fase_1.6_Procedimiento]] |
