## Fase 8 · Apartado 7 — 🚩 Resolución de problemas

> **[Módulo: SOR — Sistemas Operativos en Red]** · **Integración del Cliente (Windows 11)**
> 🧭 Índice de la fase: [[Fase_8]]
>
> **📍 Cuándo se lee:** **Cuando algo no salga.** Búscate por el síntoma.

---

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

---

| ← Anterior | 🧭 Índice | Siguiente → |
| :--- | :---: | ---: |
| [[Fase_8.6_Procedimiento]] | [[Fase_8]] | [[Fase_8.8_Punto_de_Control]] |
