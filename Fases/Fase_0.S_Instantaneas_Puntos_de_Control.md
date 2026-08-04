## 💾 Puntos de control: cómo volver atrás

### El seguro que te permite experimentar sin miedo

> **[Módulo: SOR — Sistemas Operativos en Red]**
> **Profesor:** Pedro Navarro Miralles · IES Jorge Juan (ALICANTE)

---

> [!warning] 📖 Cómo se usa este documento
> **Esto no es una fase y no se entrega.** Es una técnica que aplicarás **al terminar cada fase**, y una instrucción que verás repetida en el apartado 8 de todas ellas.
>
> Léelo **una vez, antes de empezar la Fase 1**.

---

### 🎯 El problema que resuelve

> [!danger] La situación que te vas a encontrar
> Estás en la Fase 4, montando el dominio. Algo sale mal, intentas arreglarlo y lo empeoras. Al cabo de una hora tu servidor está en un estado que no entiendes y que no se parece a nada de lo que describe el manual.
>
> **Sin punto de control, solo tienes una opción: empezar de cero.** Con uno, vuelves al último estado bueno en minutos y repites solo la fase que se torció.

> [!success] Y sirve para algo más: para experimentar
> Un punto de control no es solo un seguro contra catástrofes. Es lo que te permite **romper cosas a propósito** para ver qué pasa.
>
> ¿Qué ocurre si te saltas un paso? ¿Si pones la máscara mal? Hazlo, míralo, aprende, y vuelve atrás.
>
> **Un administrador que puede volver atrás experimenta. Uno que no, obedece instrucciones por miedo a romper algo.**

---

### 🛠️ Cómo se hace en Hyper-V

> [!example] Tomar un punto de control
> 1. **Apaga la VM** desde dentro.
> 2. En el **Administrador de Hyper-V**, clic derecho sobre la VM → **`Punto de control`**.
> 3. Renómbralo a **`Fase N terminada`** en el panel inferior.
>
> Por PowerShell, más fiable que buscar el menú:
> ```powershell
> Checkpoint-VM -Name "WindowsServer" -SnapshotName "Fase N terminada"
> ```

> [!example] Verificar y restaurar
> ```powershell
> Get-VMSnapshot -VMName "WindowsServer"
> Restore-VMSnapshot -VMName "WindowsServer" -Name "Fase N terminada" -Confirm:$false
> ```
> ⚠️ **Restaurar borra todo lo posterior.**

> [!info] ℹ️ Estándar frente a producción
> Hyper-V ofrece dos tipos. Los **de producción** usan el servicio de instantáneas de Windows (VSS) y dejan el sistema en un estado consistente, como si se hubiera apagado bien — **son los que quieres para un servidor con Active Directory**. Los **estándar** guardan también la memoria, pero pueden dejar bases de datos a medias.
>
> Para este proyecto: **punto de control de producción, con la VM apagada.**
---

> [!summary] 🎓 Qué has aprendido
> Que **antes de tocar algo importante, se guarda el estado al que poder volver**. Cambia el nombre según dónde estés —instantánea, punto de control, snapshot, imagen— pero la idea es la misma en todas partes, y en el código se llama `commit`.
>
> **No avances sin poder retroceder.**
