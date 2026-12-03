<div align="center">

# DeskLink

**Convierte un móvil Android en el panel de control de tu PC con Windows.**

Música y volumen · Comandos y atajos · Macros y escenas · Avisos del PC · Modo mesita

[**⬇ Descargar la última versión**](https://github.com/Farfend/desklink-releases/releases/latest)

</div>

---

> Este repositorio **solo contiene los instaladores del agente de Windows**. El código fuente no está publicado aquí.

## Qué es

DeskLink se compone de dos partes que hablan entre sí por tu red local o por cable USB:

| Parte | Qué hace |
|---|---|
| **Agente de Windows** (este repositorio) | Corre en la bandeja del sistema, junto al reloj. Ejecuta lo que le pide el móvil. |
| **App de Android** | Es el mando: escritorio con reloj, música, mezclador de volumen, comandos, escenas y avisos. La app se distribuye aparte. |

No hay nube, ni cuentas, ni servidores de por medio: el móvil y el PC se hablan directamente.

## Qué puedes hacer

- 🎵 **Música y volumen:** carátula, play/pausa, siguiente, volumen general, mezclador por aplicación y cambio de salida de audio.
- ⚡ **Comandos:** abrir apps (con su icono real), atajos de teclado, texto y secuencias. Botones que se iluminan si la app está abierta.
- 🤖 **Macros con condiciones:** «si OBS está abierto, entonces…», esperar a que algo ocurra, repetir pasos, cambiar el volumen o la salida de audio.
- 🎬 **Escenas:** un toque y el PC entero cambia (Dormir, Trabajo, Cine, Juego…).
- 🔔 **Avisos en el móvil:** descarga terminada, poco espacio en disco, CPU o GPU al límite, una app que se cierra.
- 🖥️ **Acciones del PC:** bloquear, apagar la pantalla, suspender, reiniciar, apagar y encender por red (Wake-on-LAN).
- 🛏️ **Modo mesita:** el móvil como reloj de cabecera, con el brillo al mínimo.
- 🔌 **Cable USB o Wi-Fi:** por cable la conexión es la más rápida y estable.

## Instalación

**Requisitos:** Windows 11 de 64 bits (probado) o Windows 10, y un móvil Android 8 o superior en la misma red (o conectado por USB).

1. Descarga `DeskLink-Setup-X.Y.Z.exe` desde la [última versión](https://github.com/Farfend/desklink-releases/releases/latest).
2. Ejecútalo. Se instala **solo para tu usuario, sin pedir permisos de administrador**, y te deja elegir:
   - *Iniciar DeskLink con Windows.*
   - *Permitir DeskLink en el Firewall de Windows* (solo redes privadas; esta opción sí pide permisos de administrador una vez).
3. DeskLink queda como un icono en la bandeja. Haz doble clic para ver el **QR de emparejamiento**.
4. En la app de Android: **Ajustes › PC › Escanear el QR del PC**. Listo.

> **Aviso de Windows SmartScreen:** el instalador todavía no está firmado con un certificado de editor, así que Windows puede mostrar «Windows protegió su PC». Pulsa **Más información › Ejecutar de todas formas** si has descargado el archivo de esta página. Puedes comprobar que es el original con la [huella SHA-256](#comprobar-la-descarga).

### Desinstalar

*Configuración › Aplicaciones › DeskLink › Desinstalar.* Te pregunta si quieres conservar tus comandos y tus móviles emparejados por si vuelves a instalarlo, y elimina la regla del firewall.

## Actualizaciones

El agente puede **actualizarse solo**, pero nunca sin tu permiso:

1. En el navegador, desde el icono de la bandeja: **Dispositivos y ajustes… › Ajustes › Actualizaciones**.
2. Pega esta dirección:

   ```
   https://github.com/Farfend/desklink-releases/releases/latest/download/latest.json
   ```
3. Una vez al día busca versiones nuevas y te avisa. Para instalar, pulsas **Instalar ahora**.

Antes de ejecutar nada, el agente comprueba la **huella SHA-256** y una **firma digital Ed25519** del instalador. Si alguien intentara colar un programa falso, se descarta.

## Seguridad y privacidad

- 🔒 **Conexión cifrada (TLS).** El agente crea su propio certificado y el móvil memoriza su huella al escanear el QR. Si alguien en la red se hace pasar por tu PC, el móvil lo rechaza.
- 🔑 **Claves que caducan.** Un móvil sin usar durante 90 días (configurable) pierde el acceso, y la app renueva sola su clave cada 30 días.
- 📱 **Control de dispositivos.** Puedes ver qué móviles están emparejados y olvidarlos al instante.
- 👆 **Bloqueo con huella o PIN** en la app, y para acciones peligrosas como apagar o reiniciar.
- 🧾 **Historial.** Qué se ejecutó, desde qué móvil y cómo acabó. Solo guarda nombres: nunca el texto que escribes ni las rutas.
- 🛡️ El móvil **solo puede ejecutar lo que tú apruebas** en el PC: le manda un identificador y es el PC quien sabe qué hace cada comando.
- 🌐 Todo ocurre en tu red local. No se envía nada a internet salvo la comprobación de actualizaciones, si la activas.
- 📂 Tus datos viven en `%LOCALAPPDATA%\DeskLink`.

## Comprobar la descarga

Cada versión incluye `latest.json` con la huella SHA-256 del instalador. Para comprobarla en PowerShell:

```powershell
Get-FileHash .\DeskLink-Setup-1.1.1.exe -Algorithm SHA256
```

El resultado debe coincidir con el campo `sha256` de `latest.json` de esa misma versión.

## Preguntas frecuentes

**El antivirus marca el instalador.**
Puede pasar con programas nuevos y sin firmar, porque DeskLink simula teclas, escucha en la red local y se inicia con Windows, igual que haría un programa malicioso (aunque este no lo es). Comprueba la huella SHA-256 y, si tu antivirus lo permite, añade una excepción. Si lo marca, avísame abriendo una *issue*.

**El móvil no conecta por Wi-Fi, pero por cable sí.**
Casi siempre es el firewall. Abre *Dispositivos y ajustes › Ajustes › Firewall de Windows* y pulsa **Permitir en el firewall**. Comprueba también que el PC y el móvil están en la misma red y que el PC no está configurado como red *pública*.

**¿Puedo usarlo fuera de casa?**
Por ahora, no: funciona en la red local o por cable USB.

**¿Se puede quitar el inicio automático?**
Sí: en la bandeja, clic derecho › *Iniciar con Windows*, o en Ajustes dentro de la página del agente.

**¿Dónde veo qué hizo una macro?**
En *Dispositivos y ajustes › Historial*.

## Versiones

Todas las versiones están en la [página de releases](https://github.com/Farfend/desklink-releases/releases). Cada una incluye el instalador y su `latest.json` firmado.

---

<sub>DeskLink es un proyecto personal. Se ofrece tal cual, sin garantía.</sub>
