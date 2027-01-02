# Privacidad

App WRCP-Todo. Fecha del aviso: 1 de enero de 2027.

## En resumen

- Sin una cuenta activada por el administrador, la app es una versión de prueba: 1 proyecto y 5 actividades. La versión web además necesita cuenta.
- La cuenta activada sincroniza tus equipos.
- Con cuenta, tus datos se cifran antes de salir: el servidor no puede leerlos.
- Con **Claude en la nube** puedes compartir los proyectos que elijas para pedir tareas desde el celular o la web. Mientras atiende cada pedido, Cloudflare ve esos proyectos; Anthropic recibe lo que Claude lee. Solo pasa si tú lo conectas.
- El código de la app no es público. La app y su documentación se descargan del repositorio público https://github.com/wrcp20/wrcp-todo.
- Tu correo y datos técnicos se usan para darte el servicio y protegerlo. No hay publicidad ni analítica.
- En el exe de Windows puedes conectar Claude Code a los proyectos que elijas. Lo que Claude lee se envía a Anthropic. Solo pasa si tú lo conectas.
- El exe y el APK consultan GitHub como máximo una vez al día para saber si hay una versión nueva. GitHub ve tu dirección IP; no se le envían datos. Se apaga en **⋮ > Buscar actualizaciones**.
- El administrador ve tu correo, fechas, espacio usado y si tu cuenta está activada o espera activación, no tus proyectos.
- Si olvidas la clave, con tu correo y tu código de recuperación pones otra desde cualquier equipo. Sin el código ni un equipo que siga abierto, solo un respaldo XML recupera tus datos.
- Puedes ver, llevarte y borrar tus datos, y reclamar.
- Responsable: quien administra el servidor. Contacto: el correo aparece dentro de la app<!--contacto-->.

## Quién es responsable

El responsable del tratamiento es quien administra el servidor al que se conecta esta app. Para preguntas, pedidos sobre tus datos o reclamos, escribe a: el correo aparece dentro de la app<!--contacto-->.

El código de la app no es público. La app se descarga, con su documentación, del repositorio público https://github.com/wrcp20/wrcp-todo. GitHub, que aloja esas descargas, trata los datos de quien las visita según su propia política.

## Qué se guarda en tu equipo

- La base de datos de tus proyectos, cifrada. Se abre con la clave de tu cuenta o, sin cuenta, con la clave de ese equipo.
- Si tienes cuenta, un archivo `cuenta.json` (en la web, un registro del navegador) con tu correo y el identificador de la cuenta, sin cifrar, y las llaves envueltas, que no sirven sin tu clave o tu código.
- Antes de convertir datos de una versión anterior, una copia cifrada de la base. **Cerrar sesión** no la borra.
- Sin cifrar: el tema, si ves cada proyecto como lista o tablero, la copia del menú de Sitios (solo si tu cuenta puede verlo) y la página de inicio del Navegador.
- Sin cifrar y fuera de la base: las sesiones, cookies y archivos temporales de los sitios que abres en el Navegador. Se borran con **Cerrar sesiones y borrar datos**.
- En el exe y el APK, dentro de la base cifrada: cuándo fue la última consulta de versiones, la última versión vista, la que dejaste para después y hasta cuándo, y si apagaste el aviso. No se sincroniza.
- Los respaldos XML y los reportes PDF que exportes no van cifrados: quien tenga el archivo puede leerlo.
- Solo si conectas Claude (exe de Windows), en `%LOCALAPPDATA%\WRCP-Todo-MCP`: el archivo `conexion.dat`, cifrado con la protección de datos de Windows de tu usuario, con el identificador de tu cuenta, la llave de tu cuenta, la clave de la copia, los proyectos que elegiste y la dirección y la clave pública del servidor; y una copia cifrada de tus datos con su propia sesión. Si pides vincular carpetas con proyectos, la copia guarda también la ruta de esas carpetas; no se sincroniza y se borra al desconectar. La copia lleva **todos** tus proyectos, porque se sincroniza como un equipo más, aunque Claude solo ve los que elegiste. No se guarda tu clave escrita ni la contraseña que recibe el servidor.
- Esa llave abre todos tus proyectos. Windows la protege frente a otros usuarios del equipo y copias del disco, **no** frente a un programa malicioso que corra con tu usuario.

En la **versión web**, la base también se guarda cifrada, en el almacenamiento del navegador (IndexedDB). El navegador guarda además sin cifrar el tema, la vista de lista o tablero, la copia del menú de Sitios (solo si tu cuenta puede verlo) y que ya viste el aviso para agregarla a la pantalla de inicio. Safari puede borrar los datos de un sitio que no usas: la copia del servidor es la que vale. **Cerrar sesión** quita la base y el registro de la cuenta.

La copia en la nube de Android no incluye los datos de la app.

## Qué se guarda en el servidor

Solo si creas una cuenta:

- Tu correo, la fecha de registro y la de tu último ingreso.
- Una huella de la contraseña con la que el servidor te reconoce. Esa contraseña se calcula en tu equipo a partir de tu clave: tu clave no sale de él.
- La llave de tu cuenta, envuelta con tu clave y con tu código de recuperación.
- Una huella del código de recuperación, para comprobar que quien pide recuperar la cuenta lo tiene: con ella no se abre nada. El código no sale de tu equipo; al recuperar, el equipo envía una prueba calculada a partir de él, que no sirve para abrir tus datos.
- Si tu cuenta está activada o espera activación. Mientras espera, el servidor no recibe tus proyectos.
- Si tu cuenta puede ver el menú de Sitios. Se decide al activarla, según si tu correo termina en @uta.edu.ec.
- Tus datos, cifrados en tu equipo, incluidos los que borraste (como una marca cifrada de borrado). Solo con la cuenta activada.
- Cuánto ocupas y cuántos registros tienes.
- Solo si usas Claude en la nube: una copia cifrada de cada proyecto compartido, con una llave distinta de la de tu cuenta; lo que Claude pide cambiar, cifrado, hasta que uno de tus equipos lo aplica o lo descarta; tu elección de proyectos y esa llave, cifradas con la de tu cuenta; y de cada conexión, la huella de su secreto y las fechas de alta y de último uso. Del código de conexión se guarda una huella y un paquete cifrado que solo abre quien tiene el código; se borran al usarlo y, si caduca sin usarse, la siguiente vez que tu cuenta usa Claude en la nube.
- Por cada sesión abierta, la dirección IP, el identificador del programa que se conecta y las horas.

## Qué puede ver el servidor y qué no

Puede ver: tu correo, cuántos registros hay, su tamaño, el orden y la hora en que cambian, y la dirección IP desde la que te conectas. Con Claude en la nube, además cuántos proyectos compartes, su tamaño, cuántas conexiones y pedidos hay y cuándo se usan.

No puede ver: nombres de proyectos, textos, fechas internas, estados, qué es cada registro, tu clave ni tu código de recuperación.

El cifrado protege según lo fuerte que sea tu clave: quien obtuviera una copia del servidor podría probar claves una a una. Usa una frase larga que no uses en otro sitio. El cifrado impide leer y falsificar, pero no impide que un servidor manipulado te entregue una versión antigua, ni que se borren datos en él.

## Claude (Anthropic)

En el exe de Windows, **Cuenta > Conectar con Claude** deja que Claude Code, en tu equipo, vea y cambie las actividades de los proyectos que elijas (sin los ocultos). No puede borrar ni tocar tu cuenta. Está apagado hasta que lo conectas.

Lo que Claude lee de los proyectos elegidos —nombre y descripción del proyecto y, de sus actividades, título, detalles, tipo, etapas, prioridad, pasos, observaciones e historial, con sus fechas y los identificadores de cada cosa, y la ruta de la carpeta que vincules— **se envía a Anthropic** para que Claude responda, ya sin el cifrado de esta app. Anthropic lo trata según su política y las condiciones del plan que tengas con ellos: https://www.anthropic.com/legal/privacy. No pongas en esos proyectos lo que no quieras que Anthropic reciba.

**Desconectar:** en **Cuenta > Conectar con Claude > Desconectar**. También se desconecta al cerrar sesión, usar el equipo sin cuenta, borrar la cuenta o entrar con otra. Se borran la llave y la copia de ese equipo y se cierra su sesión. Sin internet se borran igual y la app avisa de que la sesión quedó sin cerrar en el servidor: para cerrarla, cambia la clave de la cuenta. Cambiar la clave o recuperar la cuenta, desde cualquier equipo, también deja sin acceso a Claude cuando su programa vuelve a conectarse con el servidor; hasta entonces, sin internet, puede seguir leyendo su copia.

**Bloquear la app no lo detiene:** Claude sigue leyendo con la app bloqueada o cerrada. Para pararlo, desconecta.

**Desinstalar** la app borra `conexion.dat`, la llave. En `%LOCALAPPDATA%\WRCP-Todo-MCP` quedan la copia cifrada, que ya no se puede abrir, y un archivo vacío (`uso.lock`). La sesión del programa no se cierra sola en el servidor (cambia la clave para cerrarla) y el registro en Claude Code se quita con `claude mcp remove --scope user wrcp-todo`.

## Claude en la nube

**Cuenta > Claude en la nube** (exe, APK y web, con la cuenta activada) deja que Claude vea y cambie, desde el celular o la web y sin la app abierta, las actividades de los proyectos que elijas (hasta 10, sin los ocultos). No puede borrar ni tocar tu cuenta. Está apagado hasta que creas un código de conexión.

- Lo compartido de cada proyecto es su nombre y descripción, los tipos de actividad que usa y los de fábrica, y sus actividades con título, detalles, etapa, prioridad, pasos, observaciones, historial, fechas e identificadores. Si un proyecto es muy grande, la copia se recorta y lo dice. Los demás proyectos no salen con esa llave.
- **Cloudflare** ejecuta el programa que atiende a Claude. Durante cada pedido tiene esos proyectos descifrados en su memoria; ve la dirección IP desde la que abres la página del código y desde la que llegan los pedidos (la de Anthropic o, con Claude Code, la de tu equipo); no anota en sus registros textos de tareas, códigos ni llaves. De cada autorización guarda, cifrados, los datos para volver a leer, entre ellos la llave de la nube; después de desconectar pueden quedar en Cloudflare hasta 30 días, ya sin servir para entrar. Su política: https://www.cloudflare.com/privacypolicy/
- **Anthropic** recibe lo que Claude lee, ya sin cifrar, y lo trata según su política y las condiciones de tu plan: https://www.anthropic.com/legal/privacy. No compartas lo que no quieras que reciba.
- En Claude, no marques «permitir siempre» en los cambios: una tarea puede llevar un texto que intente dar órdenes.
- En Claude se pega el código de conexión, **nunca** la clave de tu cuenta. El código sirve una vez y caduca a los 10 minutos.

**Desconectar** (una conexión o todas) corta el acceso en el servidor al momento; al quedar sin ninguna, se borran las copias, los pedidos pendientes y la elección, y la llave de la nube no se vuelve a usar. Desconectar una sola conexión no cambia la llave: si crees que alguien te robó un código o un acceso, usa **Desconectar todo**. Cambiar la clave de la cuenta o recuperarla desconecta todo. Dejar de compartir un proyecto quita su copia en el momento; ocultarlo o borrarlo, en cuanto la app de uno de tus equipos lo ve, aunque la sincronización falle. Sin conexión con el servidor no se puede quitar: la pantalla lo avisa y se reintenta. Desactivar la cuenta impide leer; borrarla lo borra todo del servidor. Quitar el conector en Claude no borra nada: usa **Desconectar**. Cerrar sesión en un equipo no desconecta.

## Para qué se usan y con qué base

- Correo, huellas de la contraseña y del código, llaves envueltas y datos cifrados: para darte la cuenta, sincronizar tus equipos y que puedas recuperarla. Base: prestar el servicio que pides al crear la cuenta (RGPD, art. 6.1.b; Ley Orgánica de Protección de Datos Personales de Ecuador, art. 7, numeral 5).
- Dirección IP, sesiones, registros técnicos, verificación contra robots y límites de espacio: para proteger el servicio y que una persona no agote el espacio de las demás. Base: interés legítimo (RGPD, art. 6.1.f; LOPDP, art. 7, numeral 8).
- La lista de cuentas que ve el administrador, con su correo y si esperan activación: para decidir quién usa la app completa y administrar el servicio. Base: interés legítimo.

- Copias de los proyectos compartidos y pedidos de Claude: para que Claude haga lo que le pides. Base: tu consentimiento, que retiras al desconectar (RGPD, art. 6.1.a; LOPDP, art. 7, numeral 1).

No se usan para otra cosa.

Dar tu correo y una clave es necesario para tener cuenta; si no quieres darlos, usa el exe o el APK sin cuenta, como versión de prueba. Si escribes mal tu correo, la cuenta queda a nombre de esa dirección y no se puede corregir.

## Quién más interviene

- **Supabase** (Supabase Pte. Ltd.): aloja las cuentas, la base de datos y el menú de Sitios. Trata los datos por encargo del responsable. Según su política, puede tratarlos en Estados Unidos, Singapur y otros países donde opera, que pueden no proteger los datos igual que el tuyo. https://supabase.com/privacy
- **Cloudflare Pages** (Cloudflare, Inc.): sirve la versión web. Como cualquier sitio, ve tu dirección IP, el navegador y qué archivos pide. No recibe tu correo, tu clave ni tus datos. La página no carga nada de otros sitios, salvo tu servidor de Supabase y la verificación de Turnstile.
- **Cloudflare Turnstile** (Cloudflare, Inc.): interviene cuando la app muestra la verificación de seguridad, para comprobar que eres una persona: al crear la cuenta, entrar en un equipo nuevo (también después de recuperarla), entrar con una clave cambiada en otro equipo, cambiar la clave, guardar un código de recuperación nuevo, borrar la cuenta, volver a entrar, conectar Claude, crear un código de Claude en la nube o, si eres administrador, guardar el menú de Sitios. Recibe señales técnicas de tu equipo, como la dirección IP, las características de la conexión cifrada, el identificador del navegador y la página desde la que se pide; según Cloudflare, las usa para detectar robots y para mejorar esa detección. No recibe tu correo, tu clave ni tus datos. En el exe y el APK la verificación es una página aparte, que también sirve Cloudflare; en la web se muestra dentro de la propia app. Su anexo de privacidad: https://www.cloudflare.com/turnstile-privacy-policy/
- **GitHub** (GitHub, Inc.): el exe y el APK le preguntan cuál es la última versión publicada, por sí solos como máximo una vez al día y además cuando pulsas **⋮ > Buscar actualizaciones**. GitHub ve tu dirección IP y la hora. La consulta no lleva tu correo, tu clave, tus datos ni ningún identificador tuyo o del equipo. Se hace con o sin cuenta. Base: interés legítimo en que uses una versión al día. Para que no salga sola, apaga **Avisarme de versiones nuevas** en **⋮ > Buscar actualizaciones**. La versión web no consulta. GitHub trata esos datos según su política: https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement
- **Cloudflare Workers** (Cloudflare, Inc.): solo si usas Claude en la nube, ejecuta el programa que lee y cambia los proyectos compartidos. Ver [Claude en la nube](#claude-en-la-nube).
- **Anthropic** (Anthropic, PBC): solo si conectas Claude, recibe lo que Claude lee de los proyectos que elegiste. Ver [Claude (Anthropic)](#claude-anthropic) y [Claude en la nube](#claude-en-la-nube).
- **El menú de Sitios:** solo lo ven el administrador y las cuentas que al activarlas tenían un correo @uta.edu.ec. Para ellas, la app lo descarga de Supabase con la sesión de la cuenta cada vez que entras, y Supabase ve entonces tu dirección IP y de qué cuenta es. A los demás no les aparece, tampoco en la versión de prueba, y la app borra la copia que hubiera en el equipo. Qué enlaces tiene lo decide el administrador, que puede cambiarlo para todas las personas: comprueba la dirección antes de escribir una contraseña en un sitio.
- **Los sitios que abres en el Navegador** (en la web, en una pestaña nueva) reciben tus datos según sus propias políticas. Los componentes del sistema que muestran las páginas (Android System WebView y Microsoft Edge WebView2) se rigen por las condiciones de Google y de Microsoft.

## Cuánto se conserva

- Tu cuenta y lo que hay en el servidor: hasta que borres la cuenta. Se borran en el momento.
- Las copias de Claude en la nube: mientras haya alguna conexión y sigas compartiendo el proyecto. Los pedidos de Claude: hasta que un equipo tuyo los aplica o los descarta (los que tu versión de la app no entiende, a los siete días de verlos) o desconectas todo. Un código sin usar deja de servir a los 10 minutos. La autorización que guarda Cloudflare: hasta 30 días después de dejar de usarse.
- Los registros técnicos de Supabase: con el plan gratuito, un día.
- Supabase puede guardar además en la base un historial de accesos con tu correo, las acciones y sus horas. Si está activado, **borrar la cuenta no borra ese historial**: pide al responsable que lo borre.
- Con el plan gratuito, Supabase no hace copias automáticas de la base. Si el responsable guarda copias propias, pregúntale cuánto las conserva.
- Lo que está en tus equipos: hasta que lo borres tú. Borrar la cuenta no lo borra. **Cerrar sesión** quita de ese equipo la base, `cuenta.json` y la copia del menú de Sitios, cuando el servidor ya lo tiene todo; quedan las copias cifradas previas a una actualización, el tema, la página de inicio del Navegador, lo que hayas exportado y, si no marcas la casilla, las sesiones de los sitios. En Android se borra al desinstalar; en Windows, desinstalar no borra la carpeta de datos (de la conexión con Claude borra `conexion.dat`; la copia cifrada queda, sin poder abrirse); en la web, al borrar los datos del sitio en el navegador.

## Tus derechos

Puedes pedir ver tus datos, corregirlos, borrarlos, llevártelos, limitar su uso, oponerte a él o pedir que se suspenda, escribiendo al contacto. No cuesta nada.

- **Verlos y corregirlos:** tus proyectos, en la app. El correo no se puede cambiar, porque forma parte del cálculo de tu clave: borra la cuenta, crea otra con el correo correcto y une los datos de tu equipo.
- **Llevártelos:** **Exportar respaldo** genera un XML con tus proyectos.
- **Borrarlos:** **Cuenta > Borrar mi cuenta**. También puedes pedirlo al contacto.
- **Reclamar:** si no estás conforme, escribe al contacto.

No se toman decisiones sobre ti ni se hacen perfiles de forma automática. La verificación contra robots sí es automática: si te rechaza siendo una persona, escribe al contacto.

## Qué se puede recuperar y qué no

- Pierdes un equipo, tienes cuenta y recuerdas la clave: **sí**, entra en otro equipo.
- Olvidas la clave y tienes tu código: **sí**, con tu correo y el código, desde cualquier equipo, aunque hayas perdido los demás. Se cierran las otras sesiones y recibes un código nuevo: cada código sirve para recuperar una sola vez.
- Tu cuenta es anterior a la versión 1.5.1: para lo anterior hace falta que antes generes un código nuevo desde un equipo ya conectado; la app lo pide. Mientras tanto, tu código solo sirve en un equipo ya conectado.
- Olvidas la clave y pierdes el código: **solo con un respaldo XML**, o exportando desde un equipo que siga con la app abierta. Si hay proyectos ocultos y el candado está cerrado, exportar pide la clave.
- Borras algo por error: **solo con un respaldo XML**.
- Borras la cuenta: **no en el servidor**; queda lo que tenga cada equipo.
- Te desactivan la cuenta: no se borra nada; lo de tus equipos sigue ahí y se puede exportar.
- Un respaldo XML solo se puede **importar** con la cuenta activada; exportarlo, siempre.
- Sin cuenta, olvidas la clave de ese equipo: **no**, salvo lo que tengas en un respaldo XML.
- Sin cuenta, pierdes el equipo o desinstalas en Android: **solo con un respaldo XML**.

Nadie, tampoco el responsable, puede darte acceso a tus datos si pierdes la clave y el código: no puede leerlos. Pero **quien tenga tu correo y tu código puede poner otra clave, ver tus datos y dejarte fuera**: guarda el código con el mismo cuidado que la clave. No hay recuperación por correo.

## Qué no hace esta app

- No lleva publicidad, analítica ni informes de fallos, y no vende datos.
- No comparte tus proyectos con otras personas.
- Los **proyectos ocultos** no son otro cifrado: quien tenga tu clave los ve.
- No hace respaldos sola: avisa cada semana para que los hagas tú.
- No garantiza disponibilidad. El servicio es gratuito: puede fallar, pausarse o cerrar. Lo de tus equipos sigue funcionando.
- No da espacio ilimitado: cada cuenta tiene 20 MB de datos cifrados, y el servidor, un tope para todos. El administrador puede desactivar una cuenta: deja de sincronizar y no se borra nada.

## Menores

Las cuentas son para personas de 16 años o más. La app no está pensada para niñas y niños.

## Cambios en este aviso

El aviso lleva su fecha. Cambia junto con las versiones de la app y cada cambio se anota en la lista de cambios de la versión. El texto vigente es el de la versión que tengas instalada o, en la web, el de la versión que muestra el sitio.
