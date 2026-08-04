## Fase 1 · Apartado 7 — 🚩 Resolución de problemas

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Infraestructura Virtual Local (Hyper-V)**
> 🧭 Índice de la fase: [[Fase_1]]
>
> **📍 Cuándo se lee:** **Cuando algo no salga.** Búscate por el síntoma.

---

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

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_1.6_Procedimiento]] | [[Fase_1]] | [[Fase_1.8_Punto_de_Control]] |
