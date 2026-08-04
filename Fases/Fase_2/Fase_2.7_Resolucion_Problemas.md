## Fase 2 · Apartado 7 — 🚩 Resolución de problemas

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Preparación Inicial del Servidor**
> 🧭 Índice de la fase: [[Fase_2]]
>
> **📍 Cuándo se lee:** **Cuando algo no salga.** Búscate por el síntoma.

---

> [!bug] Troubleshooting (¿Algo no va bien?)
> | Problema | Causa Probable | Solución Sugerida |
> | :--- | :--- | :--- |
> | `Rename-Computer` no pide reinicio y el nombre no cambia. | Se ejecutó sin permisos de administrador. | Cierra PowerShell y vuelve a abrirlo con `Ejecutar como administrador`. Repite el comando. |
> | `New-NetIPAddress` da error "no se puede encontrar el objeto". | El `ifIndex` indicado no corresponde a ningún adaptador existente. | Ejecuta `Get-NetAdapter` de nuevo y confirma el número correcto antes de repetir el comando. |
> | La IP `10.10.10.10` no responde a `ping` desde el host. | El adaptador virtual de la VM no está conectado al conmutador `vSwitch-BOOCHANLAB` correcto en la configuración de Hyper-V. | En Hyper-V Manager: `Configuración de la VM → Redes` y confirma que el adaptador apunta al conmutador correcto. |
> | `Install-Module -Name PSWindowsUpdate` falla o se queda colgado. | El adaptador `Default Switch` no tiene salida a internet, o el repositorio de PowerShell Gallery no está confiado. | Comprueba `Test-Connection 8.8.8.8`. Si pide confirmar el repositorio como "no confiable", responde `S` (Sí) o añade `-Force` al comando. |
> | Escritorio Remoto no conecta tras activarlo. | El firewall bloquea la conexión, o el usuario no pertenece al grupo de Usuarios de Escritorio remoto. | Repite `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"` y comprueba que el usuario es Administrador local. |

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_2.6_Procedimiento]] | [[Fase_2]] | [[Fase_2.8_Punto_de_Control]] |
