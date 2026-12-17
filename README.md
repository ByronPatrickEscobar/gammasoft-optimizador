# GAMMASOFT OPTIMIZADOR
Utilidad de escritorio todo-en-uno para **Windows 10 y Windows 11** diseñada para monitorear el hardware en tiempo real y optimizar el rendimiento general del sistema.

---

## Descarga oficial (v1.0.0)

* **Instalador Windows:** [Descargar Setup_Gammasoft_Optimizador_v1.0.0.exe](https://github.com/ByronPatrickEscobar/gammasoft-optimizador/releases/download/v1.0.0/Setup_Gammasoft_Optimizador_v1.0.0.exe)
* **Versión Portable (Sin instalación):** [Descargar Gammasoft_Optimizador_v1.0.0_Portable.zip](https://github.com/ByronPatrickEscobar/gammasoft-optimizador/releases/download/v1.0.0/Gammasoft_Optimizador_v1.0.0_Portable.zip) *(12.91 MB — descomprimir y ejecutar `GAMMASOFT_OPTIMIZADOR.exe`)*


* **Ver todas las versiones:** [Sección de Releases](https://github.com/ByronPatrickEscobar/gammasoft-optimizador/releases)
* **Sistema operativo:** Windows 10 / Windows 11 (64 bits)

---

> [!NOTE]
> **Nota sobre la advertencia de Windows Defender SmartScreen:**
> Al tratarse de un proyecto independiente recién publicado y sin certificado digital comercial, Windows puede mostrar la pantalla *"Windows protegió su PC"* la primera vez que lo ejecutes. La aplicación ha sido analizada y verificada como segura (**0/61 detecciones** en VirusTotal). Para abrirla con normalidad, haz clic en **"Más información"** y luego en **"Ejecutar de todas formas"**.

---

## Funciones principales

* **Monitoreo en tiempo real:** Lectura de uso y temperaturas de CPU, GPU y memoria RAM.
* **Limpieza del sistema:** Eliminación segura de archivos temporales, caché y papelera.
* **Gestión de procesos e inicio:** Control de aplicaciones en segundo plano y programas que arrancan con Windows.
* **Ajustes de red y rendimiento:** Optimización de latencia para Ethernet/Wi-Fi y herramientas integradas de reparación del sistema (`SFC` y `DISM`).

---

## Verificación de integridad (SHA-256)

Para comprobar que los archivos oficiales no han sido modificados durante la descarga, verifica su huella digital antes de ejecutarlos:

### Instalador (`Setup_Gammasoft_Optimizador_v1.0.0.exe`)
* **SHA-256:** `1593bfff6abc0ed7b86711386a3af6d28159b8a4ff1222a203ec9a86aec77b0f`
* **MD5:** `c7e7112c515e1358425f3b5dcb48ef98`

### Versión Portable (`Gammasoft_Optimizador_v1.0.0_Portable.zip`)
* **SHA-256:** `67442e9ec2a1c5f9913fcd73d31f5cf80dc1c3828f6e218b8bb7578be3f47d5d`

**Cómo comprobarlo en Windows (PowerShell / CMD):**
```powershell
certutil -hashfile Setup_Gammasoft_Optimizador_v1.0.0.exe SHA256
