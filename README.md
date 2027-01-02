<img src="imagenes/icono.png" width="96" alt="Icono de WRCP-Todo">

# WRCP-Todo

Organiza tus proyectos y actividades en Windows, Android, iPhone y el navegador, con tablero, historial y sincronización cifrada entre tus equipos.

**[Descargar para Windows y Android](https://github.com/wrcp20/wrcp-todo/releases/latest)** · **[Abrir la versión web](https://wrcp-todo.pages.dev)** · [Cambios de cada versión](CAMBIOS.md) · [Privacidad](PRIVACIDAD.md)

![Tablero de un proyecto en la computadora, con las actividades en columnas por etapa](imagenes/escritorio-tablero.png)

Este repositorio tiene la documentación y las descargas. El código de la aplicación no es público.

## Contenido

- [Qué hace](#qué-hace)
- [Empezar paso a paso](#empezar-paso-a-paso)
- [Usar la app](#usar-la-app)
- [Actualizar](#actualizar)
- [Seguridad y límites](#seguridad-y-límites)
- [Ayuda](#ayuda)

## Qué hace

Funciones de la versión 1.8.0.

### Proyectos y actividades

- Crea proyectos con nombre y descripción, y dentro de cada uno sus actividades.
- Cada actividad guarda título, detalles, prioridad, ambiente, versión y un enlace.
- Agrega **pasos** para marcar y **observaciones** con su fecha. Si avanzas con pasos sin marcar, la app pregunta antes.
- El **historial** muestra cuándo cambió de etapa y cuánto duró en cada una.

<p>
  <img src="imagenes/android-proyectos.png" width="240" alt="Lista de proyectos en Android">
  <img src="imagenes/android-actividad.png" width="240" alt="Una actividad con su estado y sus pasos en Android">
  <img src="imagenes/android-tablero.png" width="240" alt="Tablero en Android, una columna a la vez">
</p>

### Lista o tablero

- Cambia entre lista y tablero en cada proyecto; la app recuerda tu elección.
- En pantalla ancha se arrastran las tarjetas. En el celular se desliza de columna en columna. **Mover a…** funciona en los dos.
- Cada actividad tiene un **tipo**, y cada tipo, sus **etapas**:

| Tipo | Etapas |
|---|---|
| General | Pendiente, En proceso, Terminado |
| Desarrollo | Por hacer, Desarrollo, Pruebas, Listo para desplegar, En producción |
| Migración de BDD | Por hacer, Script y respaldo, Probada, Ejecutada en producción, Verificada |
| Configuración | Por hacer, Aplicando, Verificada |

Puedes cambiar esos tipos, crear los tuyos, ordenar sus etapas y archivar los que no uses.

![Historial de una actividad, con la fecha y la duración de cada etapa](imagenes/escritorio-actividad.png)

### Varios equipos

- Con una cuenta activada ves los mismos proyectos en todos tus equipos.
- **Funciona sin internet.** Los cambios se guardan en el equipo y se suben cuando vuelve la conexión.
- Si cambias lo mismo en dos equipos, queda lo más reciente.

### Reporte y respaldo

- **Reporte PDF** de un proyecto, con los estados y tipos que elijas.
- **Respaldo XML** de todos tus proyectos, para guardarlo o importarlo después. La app te lo recuerda cada 7 días.

Ninguno de los dos va cifrado: guárdalos en un lugar seguro.

<img src="imagenes/reporte-pdf.png" width="420" alt="Primera página de un reporte PDF">

### Navegador y sitios

- **Navegador con pestañas** dentro de la app, en Windows y Android.
- **☰ Sitios:** un menú de enlaces que prepara el administrador. Solo aparece en las cuentas con permiso. En la web, cada sitio se abre en una pestaña nueva.

### Claude Code (Windows)

- Conecta Claude Code con los proyectos que elijas para consultar, crear, mover de etapa, marcar pasos y comentar. No puede borrar.
- Lo que escribe llega a todos tus equipos, marcado con «Claude:».
- **Lo que Claude lee se envía a Anthropic.** Elige solo los proyectos que quieras compartir; puedes desconectarlo cuando quieras.

### Claude en la nube (Windows, Android y web)

- Pide tareas a Claude desde el celular, la web o cualquier PC, aunque la app esté cerrada: consultar, crear, mover de etapa, marcar y agregar pasos, y comentar. No puede borrar.
- Eliges hasta 10 proyectos. Ves las conexiones y las cortas cuando quieras con **Desconectar**.
- **Cloudflare ve esos proyectos mientras atiende cada pedido y Anthropic recibe lo que Claude lee.** Los demás siguen cifrados.

### Privacidad y seguridad

- Tus datos se guardan cifrados, y con cuenta se cifran **antes** de subir.
- **Proyectos ocultos**, que solo se ven al escribir tu clave.
- La app se bloquea a los 5 minutos de salir de ella y a los 15 sin usarla.
- Puedes recuperar la cuenta con tu correo y tu código de recuperación.
- Tema claro, oscuro o automático.

![La app en tema oscuro](imagenes/escritorio-oscuro.png)

### Qué cambia en cada equipo

| | Windows | Android | iPhone y navegador |
|---|---|---|---|
| Proyectos, tablero, historial, PDF y respaldo | Sí | Sí | Sí |
| Funciona sin internet | Sí | Sí | No: la necesita para abrirse |
| Usar sin cuenta (prueba) | Sí | Sí | No |
| Navegador con pestañas | Sí | Sí | No |
| Conectar con Claude Code (en esa PC) | Sí | No | No |
| Claude en la nube | Sí | Sí | Sí |

## Empezar paso a paso

### 1. Instala la app

| Equipo | Qué descargar | Requisitos |
|---|---|---|
| **Windows** | `WRCP-Todo-<versión>-Instalador.exe` | Windows 10 u 11 de 64 bits. No pide permisos de administrador |
| **Android** | `WRCP-Todo-<versión>.apk` | Celular de 64 bits (arm64) |
| **iPhone, iPad y otros** | Nada: abre [wrcp-todo.pages.dev](https://wrcp-todo.pages.dev) | iOS 16 o un navegador actualizado, y una cuenta |

**En Windows**

1. Abre la [última versión](https://github.com/wrcp20/wrcp-todo/releases/latest) y descarga el instalador.
2. Ábrelo. Si aparece «Windows protegió su PC», toca **Más información** y **Ejecutar de todas formas**: el instalador no tiene firma comercial.
3. Sigue los pasos del instalador.

El navegador integrado necesita WebView2. Windows 11 ya lo trae; en Windows 10, la app ofrece el enlace si falta.

**En Android**

1. Desde el celular, abre la [última versión](https://github.com/wrcp20/wrcp-todo/releases/latest) y descarga el `.apk`.
2. Ábrelo y permite instalar desde esa fuente si el celular lo pide.
3. Toca **Instalar**.

**En iPhone o iPad**

1. Abre [wrcp-todo.pages.dev](https://wrcp-todo.pages.dev) en Safari.
2. Toca **Compartir** y **Agregar a inicio**.
3. Entra siempre desde el icono nuevo.

**Comprueba la descarga (opcional).** Descarga la app solo desde aquí. Cada versión publica la suma SHA-256 de sus archivos; en Windows se comprueba con PowerShell:

```powershell
Get-FileHash .\WRCP-Todo-1.8.0-Instalador.exe
```

### 2. Crea tu cuenta

<img src="imagenes/android-acceso.png" width="240" alt="Pantalla de entrada con correo y clave">

1. Escribe tu correo y una clave de 12 caracteres o más. Una frase larga es fácil de recordar.
2. Lee el aviso de privacidad y toca **Crear cuenta**.
3. **Guarda el código de recuperación** que muestra la app, fuera de ese equipo.

En Windows y Android también puedes tocar **Probar sin cuenta**.

### 3. Pide la activación

Sin activar, la app es una **versión de prueba**: 1 proyecto y 5 actividades, en un solo equipo.

1. Escribe al contacto que muestra la app e indica el correo de tu cuenta.
2. Cuando la activen, la app se desbloquea sola y conserva lo que hiciste.

Puedes exportar tus datos en cualquier momento, también sin activar.

### 4. Conecta tus otros equipos

1. Instala la app en el otro equipo.
2. Entra con el mismo correo y la misma clave.
3. Espera a que termine de sincronizar.

Si ese equipo ya tenía proyectos sin cuenta, ábrelo con su clave y entra desde **⋮ > Cuenta**: se unen a los de tu cuenta.

## Usar la app

| Quiero… | Cómo |
|---|---|
| Crear un proyecto | En **Proyectos**, toca **Proyecto** |
| Crear una actividad | Abre el proyecto y toca **Actividad** |
| Avanzar una actividad | Arrástrala en el tablero o usa **Mover a…** |
| Crear o cambiar tipos y etapas | **⋮ > Tipos y etapas** |
| Generar un reporte | Abre el proyecto y toca el botón de PDF |
| Guardar un respaldo | **⋮ > Exportar respaldo**, o su botón en pantallas anchas |
| Recuperar un respaldo | **⋮ > Importar respaldo**, o su botón. Necesita la cuenta activada |
| Ocultar un proyecto | Edítalo y marca **Proyecto oculto**. Se ve al abrir el candado con tu clave |
| Abrir un sitio | **☰ Sitios**, si tu cuenta tiene permiso |
| Usar tus proyectos desde Claude Code | En Windows, **⋮ > Cuenta > Conectar con Claude** y sigue los pasos. No marques «permitir siempre» en lo que escribe |
| Usar tus proyectos desde Claude en el celular o la web | **⋮ > Cuenta > Claude en la nube**: elige los proyectos, crea el código, agrega en Claude un conector con la dirección que muestra la app y pega ahí el código, **nunca tu clave**. El código dura 10 minutos. No marques «permitir siempre» |
| Saber si hay una versión nueva | **⋮ > Buscar actualizaciones**, en Windows y Android |
| Cambiar la clave o el código | **⋮ > Cuenta** |
| Dejar la app cerrada con clave | **⋮ > Bloquear ahora** |
| Quitar tus datos de un equipo | **⋮ > Cerrar sesión**. Siguen en tu cuenta |

<img src="imagenes/android-sitios.png" width="240" alt="Menú de sitios abierto en Android">

### Si olvidas tu clave

1. En la entrada, toca **Olvidé mi clave**.
2. Escribe tu correo y tu **código de recuperación**.
3. Pon una clave nueva y guarda el código nuevo: el anterior deja de servir.

- Puedes generar otro código en **⋮ > Cuenta**, con tu clave. **Si tu cuenta es anterior a la 1.5.1, genera uno nuevo.**
- **Cuida el código como tu clave:** quien tenga tu correo y tu código puede entrar en tu cuenta.
- Sin la clave y sin el código nadie puede recuperar tus datos, tampoco el administrador. Solo sirve un respaldo XML, o exportar desde un equipo que siga con la app abierta.

## Actualizar

1. Exporta un respaldo XML y guárdalo fuera del equipo.
2. Instala la versión nueva encima, **sin desinstalar**. En Android, desinstalar borra los datos de ese celular.
3. Actualiza todos tus equipos.

Desde la 1.6.0, la app de Windows y Android avisa cuando hay una versión nueva y **Descargar** abre su página. No instala nada sola.

La versión web se actualiza sola: cuando haya una nueva, la app te avisa para recargar.

## Seguridad y límites

- Quien administra el servidor ve tu correo, fechas y espacio usado. **No puede leer tus proyectos ni tu clave.**
- Cada cuenta tiene 20 MB, que alcanzan para miles de actividades.
- La app no protege un equipo con programas maliciosos ni uno que dejas abierto.
- El servicio es gratuito y no garantiza disponibilidad. Conserva tus respaldos.

El detalle está en el [aviso de privacidad](PRIVACIDAD.md).

## Ayuda

- ¿Encontraste un fallo o tienes una idea? Abre un [reporte](https://github.com/wrcp20/wrcp-todo/issues). Es público: **no escribas claves, códigos de recuperación ni datos personales.**
- Para asuntos de tu cuenta o tus datos, usa el contacto que aparece en la app, en **Privacidad**.
