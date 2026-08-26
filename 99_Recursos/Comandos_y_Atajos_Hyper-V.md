# 🖥️ Comandos y Atajos de Hyper-V

Esta guía no existe en Bloque 4 · Azure (Azure) ni en Bloque 4 · AWS (AWS), porque allí la "máquina" ya viene creada por el proveedor cloud. En **Bloque 3 (Windows en local) tú eres quien crea, configura y administra el hipervisor**, así que necesitas dominar la interfaz de Hyper-V Manager tanto como los cmdlets de PowerShell y Active Directory. Úsala como referencia rápida a lo largo de las Fases 1 y 8 (creación de VMs) y en cualquier momento que necesites un checkpoint de seguridad.

> [!info] Interfaz gráfica, no terminal
> A diferencia del resto del Diccionario de Comandos (que son órdenes de texto de PowerShell), la mayoría de las acciones de esta guía se hacen con el **Administrador de Hyper-V** (Hyper-V Manager), la ventana principal del programa. Se indican las rutas de menú tal como aparecen en Windows Server 2025 / Windows 11 — en versiones distintas el texto exacto puede variar ligeramente, pero la ubicación es la misma. Muchas acciones también tienen su equivalente en PowerShell con el módulo `Hyper-V`, indicado entre paréntesis.

---

## 🏗️ 1. Crear y configurar una VM

### Crear una máquina virtual nueva
> **Ruta:** `Administrador de Hyper-V → [tu equipo] → Nuevo → Máquina virtual...`

> [!example] Valores usados en Bloque 3 (Windows en local) (Fase 1 y Fase 8)
> | VM | Generación | RAM | vCPU | Disco (VHDX dinámico) | Uso |
> | :--- | :--- | :--- | :--- | :--- | :--- |
> | `WindowsServer` | Generación 2 | 4096 MB | 2 | 64 GB | Controlador de Dominio (AD DS) |
> | `Cliente-Windows11` | Generación 2 | 4096 MB (6144 MB si el host tiene ≥16 GB) | 2 | 40 GB | Cliente de dominio |
>
> El disco **VHDX de expansión dinámica** es el recomendado siempre: el archivo empieza pequeño y crece según se necesita, en vez de reservar de golpe todo el espacio.
>
> > [!important] 💡 Generación 2, siempre
> > A diferencia de VirtualBox (que no distingue "generaciones"), Hyper-V ofrece VMs de **Generación 1** (BIOS clásica) y **Generación 2** (UEFI). Windows Server 2025 y Windows 11 requieren Generación 2 — Windows 11, además, exige TPM virtual y Secure Boot, que solo están disponibles en Generación 2. Si te equivocas y creas una VM de Generación 1, lo más sencillo es borrarla y volver a crearla desde cero: no se puede cambiar de generación después.

### Cambiar la RAM o CPU asignada (VM apagada)
> **Ruta:** Selecciona la VM → `Configuración` → `Hardware → Memoria` (RAM) o `Procesador` (vCPU)
> **PowerShell:** `Set-VMMemory -VMName "WindowsServer" -StartupBytes 4096MB` (VM apagada)

> [!caution] ⚠️ Solo con la VM apagada
> Hyper-V no permite cambiar la memoria de inicio ni el número de vCPU mientras la VM está encendida — salvo que actives Memoria Dinámica, algo que este itinerario no usa para mantener el comportamiento predecible. Apaga la VM primero (`Apagar` desde Hyper-V Manager, o `Stop-Computer`/`shutdown /s` desde dentro de Windows).

### Montar/desmontar una ISO en la unidad de DVD virtual
> **Ruta:** `Configuración de la VM → Unidad de DVD` → `Imagen: [Examinar...]`

> [!example] Uso en Bloque 3 (Windows en local)
> - Fase 1: montar la ISO de Windows Server 2025 (evaluación, Centro de evaluación de Microsoft) para instalar el servidor.
> - Fase 8: montar la ISO de Windows 11 para instalar la VM cliente.
> - Al terminar la instalación, puedes desmontar la ISO manualmente (`Ninguno`) o dejarla montada — a diferencia de VirtualBox, Hyper-V no la expulsa automáticamente.

---

## 🌐 2. Redes: `Default Switch` y Conmutador Interno

Esta es la parte más importante y la que más errores genera en Bloque 3 (Windows en local). Repásala junto con la Fase 1.

### Habilitar y configurar un adaptador de red de una VM
> **Ruta:** Selecciona la VM (apagada, o en caliente para algunos cambios) → `Configuración → Adaptador de red` (o `Agregar hardware → Adaptador de red` para añadir uno nuevo)

> [!example] Configuración estándar del proyecto
> | Adaptador | Conectado a | Uso |
> | :--- | :--- | :--- |
> | **Adaptador 1** | `Default Switch` | Salida a Internet (Windows Update, activación, descarga de RSAT) |
> | **Adaptador 2** | `vSwitch-BOOCHANLAB` (conmutador Interno) | Comunicación aislada servidor ↔ cliente ↔ host, `10.10.10.0/24` |

### Crear o editar un conmutador virtual
> **Ruta:** `Administrador de Hyper-V → panel derecho → Administrador de conmutadores virtuales...`

> [!example] Configuración de `vSwitch-BOOCHANLAB` en Bloque 3 (Windows en local) (Fase 1)
> 1. Selecciona el tipo **`Interno` (Internal)** — no `Externo` (que expondría la VM a la red física del instituto) ni `Privado` (que ni siquiera dejaría participar al host).
> 2. Nombre **EXACTO**: `vSwitch-BOOCHANLAB` — todas las fases siguientes y la VM cliente usan este mismo nombre; un error de tecleo aquí rompe la coherencia de todo el proyecto.
> 3. Pulsa `Aplicar` y `Aceptar`. Windows crea automáticamente en el **host** un adaptador nuevo `vEthernet (vSwitch-BOOCHANLAB)`.
>
> > [!important] 💡 Diferencia clave con VirtualBox: aquí no hay DHCP que desactivar
> > La Red Solo Anfitrión de VirtualBox traía un servidor DHCP activado por defecto, que había que desactivar a mano. Un conmutador **Interno** de Hyper-V **nunca trae DHCP propio** — no hay nada que desactivar, simplemente asignas las IPs a mano tanto en el host (`New-NetIPAddress` sobre `vEthernet (vSwitch-BOOCHANLAB)`) como dentro de cada VM.

### Asignar IP fija al adaptador del host (`vEthernet`)
> **PowerShell (como administrador), en el host:**
> ```powershell
> New-NetIPAddress -InterfaceAlias "vEthernet (vSwitch-BOOCHANLAB)" -IPAddress 10.10.10.1 -PrefixLength 24
> ```
> **Ruta gráfica alternativa:** `Panel de control → Redes e Internet → Centro de redes y recursos compartidos → Cambiar configuración del adaptador → vEthernet (vSwitch-BOOCHANLAB) → Propiedades → TCP/IPv4`

### Comprobar qué conmutadores virtuales existen y su tipo
> **Ruta:** Misma ventana que arriba (`Administrador de conmutadores virtuales...`). Muestra el nombre, el tipo (Externo/Interno/Privado) y las notas de cada uno.
> **PowerShell:** `Get-VMSwitch`

> [!tip] 💡 Diagnóstico rápido: ¿por qué dos VMs no se ven?
> La causa más común de que el servidor y el cliente Windows 11 no se vean entre sí es que **cada uno esté conectado a un conmutador interno distinto** (por ejemplo, si al crear la segunda VM se seleccionó por error un conmutador nuevo en lugar de reutilizar `vSwitch-BOOCHANLAB`). Verifica en `Configuración → Adaptador de red` de ambas VMs que el nombre del conmutador virtual coincide exactamente.

---

## 📸 3. Checkpoints (instantáneas)

Los checkpoints son la red de seguridad de Bloque 3 (Windows en local): te permiten volver atrás si rompes algo en una fase, sin repetir toda la práctica desde cero. Hyper-V los llama "Puntos de comprobación" (Checkpoints); es el mismo concepto que un snapshot de VirtualBox.

### Crear un checkpoint
> **Ruta:** Selecciona la VM → panel derecho → `Punto de comprobación` (o clic derecho sobre la VM → `Punto de comprobación`)
> **PowerShell:** `Checkpoint-VM -Name "WindowsServer" -SnapshotName "Fase4-DominioProvisionado"`

> [!tip] 💡 Cuándo tomar un checkpoint en Bloque 3 (Windows en local)
> - Justo después de terminar la **Fase 1** (VM instalada y con red verificada) — así nunca tienes que reinstalar Windows Server desde cero.
> - Justo después de terminar la **Fase 4** (dominio promocionado con `Install-ADDSForest`) — es el paso más largo y más propenso a fallos; si algo se rompe en la Fase 5, 6 o 7, puedes volver aquí sin re-promocionar el dominio.
> - Antes de cualquier paso marcado como `⚠️ crítico` en las tablas de troubleshooting de las fases (por ejemplo, antes de aplicar `DefaultInboundAction Block` en la Auditoría Final).

### Restaurar (aplicar) un checkpoint
> **Ruta:** Panel inferior, pestaña "Puntos de comprobación" → clic derecho sobre el checkpoint deseado → `Aplicar...`
> **PowerShell:** `Restore-VMSnapshot -VMName "WindowsServer" -Name "Fase4-DominioProvisionado"`

> [!caution] ⚠️ Aplicar borra el estado posterior
> Al aplicar un checkpoint, **todo lo que hiciste después de tomarlo se pierde** (a menos que también hayas tomado un checkpoint posterior). Es como una máquina del tiempo de un solo sentido salvo que guardes puntos intermedios.

### Eliminar un checkpoint antiguo
> **Ruta:** Clic derecho sobre el checkpoint → `Eliminar punto de comprobación`
> **PowerShell:** `Remove-VMSnapshot -VMName "WindowsServer" -Name "Fase1-Base"`

> [!tip] 💡 ¿Por qué borrar checkpoints?
> Cada checkpoint ocupa espacio en disco (guarda los cambios del disco virtual desde ese punto, en un archivo `.avhdx` diferencial). Si el disco del host anda justo de espacio, borra los checkpoints de fases ya superadas y verificadas — por ejemplo, una vez completada y evaluada la Fase 8, ya no necesitas el checkpoint de la Fase 1.

---

## ⚡ 4. Otros comandos útiles de Hyper-V Manager

### Apagar una VM de forma segura vs. forzada
> **Ruta:** Clic derecho sobre la VM en ejecución
> - **`Cerrar sesión...` (Shut Down):** equivalente a pulsar el botón de apagado de un PC real — Windows se apaga de forma ordenada, guardando el estado de servicios como AD DS. **Es la opción recomendada siempre que sea posible**, especialmente antes de reiniciar tras editar cuotas FSRM o reglas de firewall.
> - **`Apagar` (Turn Off):** equivalente a desenchufar el cable de corriente. Solo úsalo si la VM está congelada y no responde — puede corromper datos si había escrituras pendientes en disco.
> **PowerShell:** `Stop-VM -Name "WindowsServer"` (ordenado, requiere integration services) · `Stop-VM -Name "WindowsServer" -TurnOff` (forzado)

### Conectar a la consola de una VM
> **Ruta:** Doble clic sobre la VM en el panel central, o clic derecho → `Conectar...`

> [!tip] 💡 Consola de Hyper-V vs. PowerShell Remoto vs. Escritorio Remoto
> La consola de **Conectar...** siempre funciona, incluso si la red todavía no está configurada — es la única opción viable en los primeros pasos de cada VM, antes de fijar la IP, y es también tu **vía de rescate** si el firewall te deja fuera por PowerShell remoto o RDP (ver la Auditoría Final). PowerShell Remoto (`Enter-PSSession`) y Escritorio Remoto (`mstsc`) son más cómodos para el trabajo diario, pero dependen de que la red y el firewall lo permitan.

### Ver la dirección MAC y otros detalles del adaptador de una VM
> **Ruta:** `Configuración de la VM → Adaptador de red → Avanzadas`

> Útil si necesitas identificar qué interfaz de red (`Ethernet`, `Ethernet 2`...) corresponde a qué adaptador de Hyper-V al hacer `Get-NetAdapter` dentro de la VM.

### Exportar/Importar una VM completa
> **Ruta:** Clic derecho sobre la VM → `Exportar...` / En el panel derecho → `Importar máquina virtual...`

> [!tip] 💡 Uso potencial en el aula
> Si el profesor prepara una VM base ya con Windows Server instalado y parcheado (Fase 2 completada) para ahorrar tiempo de clase, la forma de distribuirla a los equipos del aula es exportarla a una carpeta y que cada alumno la importe en su propio Hyper-V — mucho más rápido que repetir la instalación completa de Windows Server en cada puesto.

### Activar la característica Hyper-V (requisito previo, Fase 1)
> **Ruta gráfica:** `Panel de control → Programas → Activar o desactivar las características de Windows` → marcar `Hyper-V` (con todas sus subcasillas)
> **PowerShell (como administrador):**
> ```powershell
> Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V -All
> ```
> Ambas vías requieren **reiniciar el equipo** para completar la activación, y solo están disponibles en Windows 11 **Pro, Enterprise o Education** — Hyper-V no existe en Windows 11 Home.
