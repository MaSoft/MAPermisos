# MAPermisos

Gestor de permisos de carpetas y accesos para servidores Windows: carpetas compartidas, permisos, altas y bajas, copias y restauración, quién está conectado, quién se conectó y cuánto tiempo, auditoría, cuentas y unidades de red.

**Software gratuito desarrollado por [Masoft.es](https://masoft.es)**

[![Descargar](https://img.shields.io/github/v/release/MaSoft/MAPermisos?label=Descargar&style=for-the-badge)](https://github.com/MaSoft/MAPermisos/releases/latest)

Más información y el manual también en [masoft.es](https://masoft.es/descargas.html#mapermisos).

![Resumen](capturas/01-resumen.webp)

## Características
- Carpetas compartidas: permisos de red, «mostrar solo lo que puede abrir», sin conexión, cifrado, cuotas, DFS y configuración SMB del servidor.
- Permisos de todo un árbol: lectura rápida en paralelo, rutas de más de 260 caracteres, editar, propietario y quitar una cuenta de una rama.
- Análisis de riesgos: todos pueden escribir, cuentas eliminadas, herencia deshabilitada, denegar, administradores sin acceso…
- Acceso real: a qué llega una cuenta, con sus grupos (también los anidados) y el permiso de red, y quién llega a cada carpeta.
- Altas y bajas en masa: copiar los permisos de una cuenta a otra, sustituir una cuenta por otra o retirarla de toda la carpeta, con vista previa.
- Copias y restauración: copia completa o por carpeta, comparar en el tiempo, restaurar en el mismo servidor o en otro y copias programadas.
- Actividad en vivo: sesiones, IP, de dónde vienen y archivos abiertos; cerrar una sesión o liberar un archivo bloqueado.
- Historial con recolector: quién se conectó, cuándo, cuánto tiempo y qué abrió, sin activar la auditoría e independiente del programa.
- Auditoría: activarla y dejarla como estaba, vigilar carpetas, eventos, sesiones de red y alertas de borrado masivo.
- Cuentas desactivadas, bloqueadas, eliminadas o sin entrar desde hace meses que todavía tienen acceso, y las unidades de red de cada perfil.
- Informes HTML con cifras, gráficas, buscador y filtros por columna; cualquier tabla también en CSV.

## Capturas

| | |
|---|---|
| ![Compartidas](capturas/02-compartidas.webp)<br>**Compartidas.** Las carpetas compartidas, su configuración y sus permisos de red. | ![Permisos](capturas/03-permisos.webp)<br>**Permisos.** Todo el árbol con propietario, herencia y los permisos de cada carpeta. |
| ![Análisis](capturas/04-analisis.webp)<br>**Análisis.** Los riesgos encontrados, por gravedad y con la acción recomendada. | ![Acceso](capturas/05-acceso.webp)<br>**Acceso.** A qué llega una cuenta y por qué: su grupo, «Todos» o una denegación. |
| ![Altas y bajas](capturas/06-altas.webp)<br>**Altas y bajas.** Copiar los permisos de una cuenta a otra viendo antes cada cambio. | ![Auditoría](capturas/07-auditoria.webp)<br>**Auditoría.** Qué apunta Windows y el registro de Seguridad; se deja como estaba. |

## Requisitos

| | |
|---|---|
| Sistema | Windows Server 2016 o posterior, o Windows 10 u 11, de 64 bits |
| Permisos | Administrador: el programa lo pide al abrirse. Sin él no se leen permisos de red, auditoría ni sesiones. |
| Dominio | Opcional. En dominio también consulta los grupos anidados y el estado de las cuentas en Active Directory. |
| Instalación | Instalador (pide permisos de administrador) o ejecutable único que se copia al servidor y se abre; no hace falta instalar nada más. |

Se ejecuta en el propio servidor. Todo cambio pide confirmación con la lista exacta de lo que va a cambiar y guarda antes una copia de cómo estaba. No envía ningún dato fuera del servidor.

## Descarga y comprobación

En [Releases](https://github.com/MaSoft/MAPermisos/releases/latest) están el instalador (`MAPermisos_Setup_v1.1.4.exe`), el ejecutable único (`MAPermisos_v1.1.4.exe`), sus huellas SHA-256 y el manual. Para comprobar que la descarga está completa, en PowerShell:

```powershell
Get-FileHash .\MAPermisos_Setup_v1.1.4.exe
Get-FileHash .\MAPermisos_v1.1.4.exe
```

Deben coincidir con `de4be22c03ac06d212d52f731b64e7ed9275d87e1cd2c8b8f87d2672fb97fedc` (instalador) y `4d2d254c3a4d3b3d29186e3abb5c05a818cd731d020020dfb4ae91537bcc679b` (ejecutable único).

## Manual

[manual_MAPermisos.html](https://github.com/MaSoft/MAPermisos/releases/latest/download/manual_MAPermisos.html): descárgalo y ábrelo en el navegador.

## Aviso legal

MAPermisos es gratuito y se entrega tal cual, sin garantía de ningún tipo. Al descargarlo y usarlo aceptas el aviso legal y las limitaciones de su manual.

> ⚠ MAPermisos cambia permisos, propietarios, auditoría y sesiones de un servidor. Aunque guarda una copia antes de cada cambio, revisa siempre la lista de cambios antes de confirmar y prueba primero en una carpeta de prueba.

**Limitaciones y exclusión de responsabilidad**
- El software se entrega «tal cual», sin garantías. El uso en servidores de producción es responsabilidad de quien lo ejecuta.
- El historial de conexiones y los eventos contienen datos personales (usuarios, equipos, IP, archivos abiertos). Su recogida y conservación deben ajustarse al RGPD y a la normativa laboral aplicable, informando a los usuarios cuando corresponda.
- El recolector y la auditoría solo apuntan lo que Windows expone; una conexión más corta que el intervalo del recolector puede no quedar apuntada.
- MAPermisos no envía ningún dato fuera del servidor.

Este repositorio solo contiene el programa compilado y su documentación. © Masoft.es. Todos los derechos reservados.
