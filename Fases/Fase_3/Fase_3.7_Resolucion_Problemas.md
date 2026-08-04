## Fase 3 · Apartado 7 — 🚩 Resolución de problemas

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Conectividad VPN (WireGuard para Windows)**
> 🧭 Índice de la fase: [[Fase_3]]
>
> **📍 Cuándo se lee:** **Cuando algo no salga.** Búscate por el síntoma.

---

> [!bug] Troubleshooting (¿No hay conexión?)
> | Problema | Causa Probable | Solución Sugerida |
> | :--- | :--- | :--- |
> | `wireguard.exe /installtunnelservice` falla con "Address already in use". | Ya hay otra interfaz VPN activa con esa IP. | Desinstala el servicio con `wireguard.exe /uninstalltunnelservice wg0` antes de volver a instalarlo. |
> | No hay ping entre `10.20.20.1` y `10.20.20.2`. | El cliente no está en el mismo conmutador interno que el servidor, o el adaptador de red del cliente está mal seleccionado en Hyper-V. | Comprueba en `Configuración de la VM → Redes` que el adaptador usado por el cliente apunta al mismo conmutador interno (`vSwitch-BOOCHANLAB`, el que configuraste en la Fase 1). |
> | WireGuard no conecta y no hay firewall cloud de por medio. | Las llaves públicas están intercambiadas incorrectamente, o el Firewall de Windows Defender está bloqueando el puerto 51820/UDP. | Verifica las llaves públicas cruzadas. Comprueba también `Get-NetFirewallRule -DisplayName "WireGuard VPN"` en el servidor. |
> | El cliente no encuentra el `Endpoint`. | Escribiste mal la IP `10.10.10.10` o el servidor no tiene esa IP activa. | Ejecuta `Get-NetIPAddress` en el servidor y confirma que `10.10.10.10` sigue asignada al adaptador de `vSwitch-BOOCHANLAB`. |

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_3.6_Procedimiento]] | [[Fase_3]] | [[Fase_3.8_Punto_de_Control]] |
