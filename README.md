<img src="imagenes/icono.png" width="96" alt="Icono de WRCP-Todo">

# WRCP-Todo

Organiza tus proyectos y actividades en Windows, Android, iPhone y el navegador, con tablero, historial y sincronización cifrada entre tus equipos.

**[Descargar para Windows y Android](https://github.com/wrcp20/wrcp-todo/releases/latest)** · **[Abrir la versión web](https://wrcp-todo.pages.dev)**

Este repositorio tiene la documentación y las descargas. El código de la aplicación no es público.

## Qué hace

- **Proyectos y actividades** con detalles, observaciones, prioridad, ambiente, versión y enlace.
- **Lista o tablero.** Cada tipo de actividad tiene sus etapas: General, Desarrollo, Migración de BDD y Configuración. Puedes cambiarlas o crear otras.
- **Pasos por actividad**, con aviso si avanzas sin marcarlos.
- **Historial** con la fecha y la duración de cada cambio.
- **Proyectos ocultos**, que solo se ven al escribir tu clave.
- **Reporte PDF** y **respaldo XML**, con recordatorio semanal.
- **Navegador con pestañas** y un menú de sitios.
- **Funciona sin internet.** Con una cuenta, sincroniza tus equipos cuando vuelve la conexión.

## Instalar

| Equipo | Archivo | Requisitos |
|---|---|---|
| **Windows** | `WRCP-Todo-<versión>-Instalador.exe` | Windows 10 u 11 de 64 bits. No pide permisos de administrador |
| **Android** | `WRCP-Todo-<versión>.apk` | Celular de 64 bits (arm64) |
| **iPhone, iPad y otros** | [wrcp-todo.pages.dev](https://wrcp-todo.pages.dev) | Un navegador actualizado y una cuenta |

- **Windows** puede mostrar «Windows protegió su PC», porque el instalador no tiene firma comercial. Toca **Más información** y **Ejecutar de todas formas**.
- **Android** pide permiso para instalar desde fuera de Play Store.
- El navegador integrado necesita WebView2 en Windows; Windows 11 ya lo trae.

En **iPhone**, abre la dirección en Safari, toca **Compartir** y **Agregar a inicio**, y entra desde el icono nuevo. La versión web necesita internet para abrirse y no tiene el navegador con pestañas.

Descarga la app solo desde aquí. Cada versión publica la suma SHA-256 de sus archivos. En Windows puedes comprobarla con PowerShell:

```powershell
Get-FileHash .\WRCP-Todo-1.5.1-Instalador.exe
```

## Probar y activar

La app se descarga libre. Sin activar es una **versión de prueba**: 1 proyecto y 5 actividades, en un solo equipo. Para usarla completa:

1. Crea tu cuenta en la app, con tu correo y una clave.
2. Pide la activación al contacto que muestra la app, indicando ese correo.
3. Cuando la activen, la app se desbloquea sola y conserva lo que hiciste.

Puedes exportar tus datos en cualquier momento, también sin activar.

## Actualizar

1. Exporta un respaldo XML y guárdalo fuera del equipo. No va cifrado.
2. Instala la versión nueva encima, **sin desinstalar**. En Android, desinstalar borra los datos de ese celular.
3. Actualiza todos tus equipos.

## Tus datos

- Se guardan cifrados en tu equipo.
- Con una cuenta, se cifran **antes** de subir: ni quien administra el servidor puede leerlos.
- Cada cuenta tiene 20 MB, que alcanzan para miles de actividades.

### Si olvidas tu clave

Toca **Olvidé mi clave** y escribe tu correo y tu **código de recuperación**: pones otra clave desde cualquier equipo y recibes un código nuevo.

- La app muestra el código al crear la cuenta. Puedes generar otro en **Cuenta**, con tu clave. Si tu cuenta es anterior a la 1.5.1, genera uno nuevo.
- **Guárdalo fuera del equipo y cuídalo como tu clave:** quien tenga tu correo y tu código puede entrar en tu cuenta.
- Sin la clave y sin el código nadie puede recuperar tus datos, tampoco el administrador. Solo sirve un respaldo XML, o exportar desde un equipo que siga con la app abierta.

El detalle está en el [aviso de privacidad](PRIVACIDAD.md).

## Ayuda

- [Cambios de cada versión](CAMBIOS.md)
- ¿Encontraste un fallo o tienes una idea? Abre un [reporte](https://github.com/wrcp20/wrcp-todo/issues). Es público: **no escribas claves, códigos de recuperación ni datos personales.**
- Para asuntos de tu cuenta o tus datos, usa el contacto que aparece en la app, en **Privacidad**.

El servicio es gratuito y no garantiza disponibilidad.
