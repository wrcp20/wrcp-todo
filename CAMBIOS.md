# Cambios

## 1.8.0 (2027-01-01)

- **Claude en la nube (exe, APK y web):** en **Cuenta**, con la cuenta activada, eliges hasta 10 proyectos y creas un código de conexión. Claude, desde el celular, la web o cualquier PC, puede ver y mover sus actividades aunque la app esté cerrada: crear, cambiar de etapa, marcar pasos, agregar pasos y comentar. No puede borrar ni tocar la cuenta.
- Lo que Claude escribe llega a tus equipos con la sincronización y lleva una observación que empieza por «Claude:».
- Ves las conexiones y cuándo se usaron, y puedes **desconectar** una o todas. Cambiar la clave de la cuenta o recuperarla desconecta todo: hay que volver a conectar.
- **Cloudflare ve los proyectos compartidos mientras atiende cada pedido y Anthropic, lo que Claude lee.** Los demás siguen cifrados como hasta ahora. El aviso de privacidad lo explica.
- No es lo mismo que **Conectar con Claude**, el programa que corre en tu PC (exe), que sigue igual.
- Las versiones anteriores siguen funcionando.

## 1.7.0 (2026-12-31)

- **Conectar con Claude (exe de Windows):** en **Cuenta**, con la cuenta activada, eliges proyectos y Claude Code puede verlos y mover sus actividades: crear, cambiar de etapa, marcar pasos y comentar. No puede borrar ni tocar la cuenta.
- Lo que escribe Claude llega a tus equipos con la sincronización normal y lleva una observación que empieza por «Claude:».
- Los proyectos ocultos y los que no elijas no existen para Claude; ocultar o borrar uno lo quita de los elegidos. Puedes cambiar la elección o **Desconectar** cuando quieras; también se desconecta al cerrar sesión, dejar o borrar la cuenta.
- **Carpeta y proyecto:** pide a Claude que vincule la carpeta de un código con su proyecto; desde ahí lista y crea en él sin que lo digas y responde cuál usó. Si trabajas en una actividad, la mueve al empezar, comenta el commit o PR al avanzar y pregunta antes de cerrarla.
- **Lo que Claude lee se envía a Anthropic.** En la PC queda la llave de tu cuenta, cifrada por Windows. El aviso de privacidad lo explica.
- El instalador trae el programa y, si Claude Code lo tiene abierto, lo cierra al actualizar: abre después una sesión nueva.

## 1.6.0 (2026-12-31)

- **Aviso de versión nueva (exe y APK):** cuando sale una versión, la lista de proyectos lo dice. **Descargar** abre su página, con los cambios y los archivos; **Ahora no** la calla 7 días, salvo que salga otra. La app no descarga ni instala nada sola.
- **Buscar actualizaciones** (menú ⋮): comprueba al momento y permite apagar **Avisarme de versiones nuevas**.
- Para saberlo, la app pregunta a GitHub como máximo una vez al día, sin enviar datos. El aviso de privacidad lo explica.
- El aviso empieza a funcionar desde esta versión: quien tenga una anterior se entera como hasta ahora.
- **Menú de sitios (☰), solo para quien tiene permiso:** lo ven el administrador y las cuentas que al activarlas tenían un correo `@uta.edu.ec`. A los demás no les aparece el botón, tampoco en la versión de prueba; el Navegador no cambia.
- El permiso se decide en el servidor al activar la cuenta: cambiar el correo después no lo da. Desactivar la cuenta lo quita, y sin permiso la app borra la copia del menú del equipo.
- El menú se descarga con la sesión de la cuenta. Más adelante, las versiones anteriores dejarán de recibir sus cambios: conviene actualizar.
- **Android:** si una página no puede abrirse en el Navegador, la app ya no la deja en blanco: explica por qué y puedes **Reintentar** o **Abrir en tu navegador**.

## 1.5.4 (2026-12-30)

- **Aviso de privacidad** actualizado.

## 1.5.3 (2026-12-30)

- **Enlaces en la versión web (iPhone y navegadores):** los sitios de **☰ Sitios** ya se abren, y una actividad con enlace tiene el botón **Abrir**.
- Si el navegador bloquea la pestaña nueva, sale un aviso con el enlace para tocarlo.
- En una actividad puedes escribir el enlace sin https://: la app lo agrega.
- Los submenús de ☰ Sitios se abren con un solo toque y el botón se lee bien en pantallas anchas.

## 1.5.2 (2026-12-30)

- **Tablero en pantallas anchas:** las columnas ocupan todo el ancho, sin dejar un hueco a la derecha.
- **Entrada en celulares pequeños:** con la letra normal cabe entera sin desplazar, con **Privacidad** a la vista.
- **Reporte PDF:** el pie de página queda separado del último texto.

## 1.5.1 (2026-12-29)

- **Recuperar la cuenta desde cualquier equipo:** **Olvidé mi clave** pide el correo y el código de recuperación, y deja poner otra clave. Se cierran las demás sesiones y recibes un código nuevo.
- **Si ya tenías cuenta, genera un código nuevo.** La app te lo pide: el anterior solo sirve en un equipo ya conectado. Generar un código pide tu clave.
- Al recuperar la cuenta o cambiar la clave, los demás equipos dejan de sincronizar enseguida.
- **Menú de sitios:** el administrador puede cambiarlo desde la app, con sitios nuevos.
- **Administración:** cada cuenta tiene una sola acción, Activar o Desactivar. Desactivar no borra nada.
- El aviso de privacidad explica la recuperación, quién decide el menú y que el código de la app no es público.

## 1.5.0 (2026-12-29)

- **Versión web** para iPhone, iPad y navegadores, con la misma cuenta y los mismos proyectos. También guarda los datos cifrados.
- **Activación:** sin activar, la app es una prueba de 1 proyecto y 5 actividades. Quien ya tenía más conserva todo y puede editarlo y exportarlo.
- **Mostrar clave:** un ojo en todos los campos de clave.
- **Olvidé mi clave** explica dónde usar el código de recuperación.
- **Bloqueo por inactividad** a los 15 minutos, sin perder lo que estabas escribiendo.
- El teclado no aprende tus claves. En Android 13 o posterior, la app sale en blanco en la lista de apps recientes.
- El aviso de privacidad explica la activación.

## 1.4.2 (2026-12-29)

- **Cerrar sesión** (menú ⋮ y pantalla Cuenta): quita los datos de ese equipo y lo deja listo para otra cuenta, solo si el servidor ya los tiene todos.
- **Bloquear ahora**: vuelve a la pantalla de la clave sin esperar, con o sin cuenta.
- Corregido: tras un error la app reintentaba sin parar. Ahora espera 1, 2, 5 y 15 minutos; «Sincronizar ahora» y volver a la app reintentan enseguida.
- El último error se sigue viendo mientras reintenta. Si el servidor rechaza algo desconocido, dice que los cambios siguen en el equipo y muestra el código técnico.
- Con la verificación de seguridad mal configurada en el servidor, el aviso lo dice en vez de pedir otro intento.

## 1.4.1 (2026-12-29)

- La app pasa a llamarse **WRCP-Todo**. Es la misma app: se actualiza encima, con los mismos datos, cuenta y clave.
- En Windows el instalador reutiliza la carpeta ya instalada y cambia los accesos directos «Actividades» por «WRCP-Todo». Si la anclaste a la barra de tareas o a Inicio, vuelve a anclarla para ver el nombre nuevo.
- Los archivos publicados pasan a ser `WRCP-Todo-<versión>.apk` y `WRCP-Todo-<versión>-Instalador.exe`.
- Icono nuevo en Android, Windows y web: una W que termina en visto. En Android 13 o posterior admite los iconos temáticos.
- El respaldo exportado se llama `wrcp-todo_<fecha>.xml`. El formato no cambia y los respaldos anteriores se siguen importando.
- Espacio por cuenta: 20 MB cifrados, con aviso al 80 %. Con la cuenta llena o suspendida, lo local sigue funcionando.
- **Borrar mi cuenta**: elimina todo del servidor; los datos de cada equipo se quedan y se abren con la misma clave.
- Administración: un administrador, nombrado en el servidor, ve las cuentas y puede suspenderlas. No puede leer proyectos ni claves.
- Captcha opcional con Cloudflare Turnstile (página en `web_captcha/`).
- Aviso de privacidad en `PRIVACIDAD.md` y dentro de la app; hay que leerlo para crear una cuenta.

## 1.4.0 (2026-12-28)

No se publicó: sus cambios llegan con la 1.4.1.

- Cuenta opcional con correo y clave: los mismos proyectos en el exe de Windows y en el APK, sincronizados y cifrados en el equipo. El servidor no puede leerlos.
- La app sigue funcionando sin internet; los cambios se suben al volver la conexión.
- Los equipos con datos se unen a la cuenta sin recifrar su base. **Usar solo en este equipo** mantiene la clave maestra.
- Cambio de clave y código de recuperación.
- Recordatorio semanal para hacer el respaldo XML, en exe, APK y web. Tras actualizar aparece la primera vez que abres la app.
- Antes de convertir los datos se guarda una copia cifrada, `actividades-v2.db`. La 1.3.0 no abre la base convertida.

## 1.3.0 (2026-12-28)

- Vista de tablero en cada proyecto, con arrastre en pantallas anchas y **Mover a…**.
- Tipos de actividad con sus propias etapas (General, Desarrollo, Migración de BDD, Configuración), editables desde la app.
- Pasos por actividad, con aviso al avanzar si quedan sin marcar.
- Proyectos ocultos, a la vista solo tras abrir el candado con la clave maestra.
- Prioridad, ambiente, versión y enlace en cada actividad.
- El historial muestra tipo, etapa y cuánto duró en cada una.
- El reporte PDF permite elegir tipos y añade etapas, datos técnicos y pasos.
- Antes de convertir los datos se guarda una copia cifrada, `actividades-v1.db`.
- **No se puede volver a la 1.2.1** después de convertir los datos, salvo usando esa copia.
- Los respaldos XML pasan a la versión 2: **no se pueden importar en versiones anteriores**. Los de la versión 1 se siguen importando.

## 1.2.1 (2026-12-27)

- El menú Sitios ahora se administra y se descarga desde Supabase. La copia guardada por versiones anteriores sigue sirviendo sin conexión.

## 1.2.0 (2026-12-27)

- El navegador con pestañas y el menú Sitios ahora también están en Android.
- Las sesiones web del celular quedan en el almacenamiento privado de la app, fuera de la base cifrada; el borrado de sesiones y datos funciona igual que en Windows.
- Descargas desde el navegador: se guardan donde elijas, con la sesión del sitio y solo desde direcciones permitidas.
- Botón Atrás del celular: retrocede la página, vuelve a Actividades y sale.
- Diseño para pantallas angostas, con menú ⋮.
- La app de Android ahora pide el permiso de internet.

## 1.1.0 (2026-12-27)

- Navegador con pestañas en el exe de Windows.
- Menú de sitios administrado en la web, en el botón Sitios de ambas secciones.
- Cada pestaña limitada a su sitio y subdominios (más los dominios siempre permitidos); lo externo se abre en el navegador normal.
- Botón para cerrar sesiones y borrar datos del navegador.

## 1.0.0 (2026-12-26)

- Proyectos y actividades con estados Pendiente, En proceso y Terminado, e historial con fechas.
- Detalles y observaciones por actividad.
- Datos cifrados con clave maestra.
- Respaldo en XML: exportar e importar.
- Reporte PDF por proyecto y estados.
- Temas claro, oscuro y automático.
- APK firmado e instalador de Windows.
