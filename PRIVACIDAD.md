# Privacidad

App WRCP-Todo. Fecha del aviso: 29 de diciembre de 2026.

## En resumen

- La app funciona sin cuenta. La cuenta solo sincroniza tus equipos.
- Con cuenta, tus datos se cifran antes de salir: el servidor no puede leerlos.
- Tu correo y datos técnicos se usan para darte el servicio y protegerlo. No hay publicidad ni analítica.
- El administrador ve tu correo, fechas y espacio usado, no tus proyectos.
- Si olvidas la clave y pierdes tus equipos, solo un respaldo XML los recupera.
- Puedes ver, llevarte y borrar tus datos, y reclamar.
- Responsable: quien administra el servidor. Contacto: el correo aparece dentro de la app<!--contacto-->.

## Quién es responsable

El responsable del tratamiento es quien administra el servidor al que se conecta esta app. Para preguntas, pedidos sobre tus datos o reclamos, escribe a: el correo aparece dentro de la app<!--contacto-->.

Este aviso corresponde a la aplicación que se descarga desde este repositorio. El código de la app no es público.

## Qué se guarda en tu equipo

- La base de datos de tus proyectos, cifrada. Se abre con tu clave de cuenta o con tu clave maestra.
- Si tienes cuenta, un archivo `cuenta.json` con tu correo y el identificador de la cuenta, sin cifrar, y las llaves envueltas, que no sirven sin tu clave o tu código.
- Antes de convertir datos de una versión anterior, una copia cifrada de la base. **Cerrar sesión** no la borra.
- Sin cifrar: el tema, si ves cada proyecto como lista o tablero, la copia del menú de Sitios y la página de inicio del Navegador.
- Sin cifrar y fuera de la base: las sesiones, cookies y archivos temporales de los sitios que abres en el Navegador. Se borran con **Cerrar sesiones y borrar datos**.
- Los respaldos XML y los reportes PDF que exportes no van cifrados: quien tenga el archivo puede leerlo.
- En la versión web, los datos quedan sin cifrar en tu navegador. No hay cuentas en la versión web.

La copia en la nube de Android no incluye los datos de la app.

## Qué se guarda en el servidor

Solo si creas una cuenta:

- Tu correo, la fecha de registro y la de tu último ingreso.
- Una huella de la contraseña con la que el servidor te reconoce. Esa contraseña se calcula en tu equipo a partir de tu clave: tu clave no sale de él.
- La llave de tu cuenta, envuelta con tu clave y con tu código de recuperación.
- Tus datos, cifrados en tu equipo, incluidos los que borraste (como una marca cifrada de borrado).
- Cuánto ocupas, cuántos registros tienes y si tu cuenta está suspendida.
- Por cada sesión abierta, la dirección IP, el identificador del programa que se conecta y las horas.

## Qué puede ver el servidor y qué no

Puede ver: tu correo, cuántos registros hay, su tamaño, el orden y la hora en que cambian, y la dirección IP desde la que te conectas.

No puede ver: nombres de proyectos, textos, fechas internas, estados, qué es cada registro, tu clave ni tu código de recuperación.

El cifrado protege según lo fuerte que sea tu clave: quien obtuviera una copia del servidor podría probar claves una a una. Usa una frase larga que no uses en otro sitio. El cifrado impide leer y falsificar, pero no impide que un servidor manipulado te entregue una versión antigua, ni que se borren datos en él.

## Para qué se usan y con qué base

- Correo, huella de la contraseña, llaves envueltas y datos cifrados: para darte la cuenta y sincronizar tus equipos. Base: prestar el servicio que pides al crear la cuenta (RGPD, art. 6.1.b; Ley Orgánica de Protección de Datos Personales de Ecuador, art. 7, numeral 5).
- Dirección IP, sesiones, registros técnicos, verificación contra robots, límites de espacio y suspensión: para proteger el servicio y que una persona no agote el espacio de las demás. Base: interés legítimo (RGPD, art. 6.1.f; LOPDP, art. 7, numeral 8).
- La lista de cuentas que ve el administrador: para administrar el servicio. Base: interés legítimo.

No se usan para otra cosa.

Dar tu correo y una clave es necesario para tener cuenta; si no quieres darlos, usa la app sin cuenta. Si escribes mal tu correo, la cuenta queda a nombre de esa dirección y no se puede corregir.

## Quién más interviene

- **Supabase** (Supabase Pte. Ltd.): aloja las cuentas, la base de datos y el menú de Sitios. Trata los datos por encargo del responsable. Según su política, puede tratarlos en Estados Unidos, Singapur y otros países donde opera, que pueden no proteger los datos igual que el tuyo. https://supabase.com/privacy
- **Cloudflare Turnstile** (Cloudflare, Inc.): interviene cuando la app muestra la verificación de seguridad, para comprobar que eres una persona: al crear la cuenta, entrar en un equipo nuevo, entrar con una clave cambiada en otro equipo, cambiar la clave, borrar la cuenta o volver a entrar. Recibe señales técnicas de tu equipo, como la dirección IP, las características de la conexión cifrada, el identificador del navegador y la página desde la que se pide; según Cloudflare, las usa para detectar robots y para mejorar esa detección. No recibe tu correo, tu clave ni tus datos. La página de la verificación también la sirve Cloudflare. Su anexo de privacidad: https://www.cloudflare.com/turnstile-privacy-policy/
- **El menú de Sitios:** el exe y el APK lo descargan de Supabase cada vez que entras en la app, también sin cuenta. Supabase ve entonces tu dirección IP.
- **Los sitios que abres en el Navegador** reciben tus datos según sus propias políticas. Los componentes del sistema que muestran las páginas (Android System WebView y Microsoft Edge WebView2) se rigen por las condiciones de Google y de Microsoft.

## Cuánto se conserva

- Tu cuenta y lo que hay en el servidor: hasta que borres la cuenta. Se borran en el momento.
- Los registros técnicos de Supabase: con el plan gratuito, un día.
- Supabase puede guardar además en la base un historial de accesos con tu correo, las acciones y sus horas. Si está activado, **borrar la cuenta no borra ese historial**: pide al responsable que lo borre.
- Con el plan gratuito, Supabase no hace copias automáticas de la base. Si el responsable guarda copias propias, pregúntale cuánto las conserva.
- Lo que está en tus equipos: hasta que lo borres tú. Borrar la cuenta no lo borra. **Cerrar sesión** quita de ese equipo la base y `cuenta.json`, cuando el servidor ya lo tiene todo; quedan las copias cifradas previas a una actualización, el tema, la página de inicio del Navegador, lo que hayas exportado y, si no marcas la casilla, las sesiones de los sitios. En Android se borra al desinstalar; en Windows, desinstalar no borra la carpeta de datos.

## Tus derechos

Puedes pedir ver tus datos, corregirlos, borrarlos, llevártelos, limitar su uso, oponerte a él o pedir que se suspenda, escribiendo al contacto. No cuesta nada.

- **Verlos y corregirlos:** tus proyectos, en la app. El correo no se puede cambiar, porque forma parte del cálculo de tu clave: borra la cuenta, crea otra con el correo correcto y une los datos de tu equipo.
- **Llevártelos:** **Exportar respaldo** genera un XML con tus proyectos.
- **Borrarlos:** **Cuenta > Borrar mi cuenta**. También puedes pedirlo al contacto.
- **Reclamar:** primero al responsable. Si no responde o no estás conforme, ante la autoridad de protección de datos: en Ecuador, la Superintendencia de Protección de Datos Personales; en la Unión Europea, la autoridad del país donde vives, trabajas o donde ocurrió el hecho.

No se toman decisiones sobre ti ni se hacen perfiles de forma automática. La verificación contra robots sí es automática: si te rechaza siendo una persona, escribe al contacto.

## Qué se puede recuperar y qué no

- Pierdes un equipo, tienes cuenta y recuerdas la clave: **sí**, entra en otro equipo.
- Olvidas la clave, tienes el código y un equipo ya conectado: **sí**.
- Olvidas la clave y pierdes todos los equipos: **solo con un respaldo XML**.
- Olvidas la clave y pierdes el código: **solo con un respaldo XML**, o exportando desde un equipo que siga con la app abierta. Si hay proyectos ocultos y el candado está cerrado, exportar pide la clave.
- Borras algo por error: **solo con un respaldo XML**.
- Borras la cuenta: **no en el servidor**; queda lo que tenga cada equipo.
- Sin cuenta, olvidas la clave maestra: **no**, salvo lo que tengas en un respaldo XML.
- Sin cuenta, pierdes el equipo o desinstalas en Android: **solo con un respaldo XML**.

Nadie, tampoco el responsable, puede restablecer tu clave ni leer tus datos. No hay recuperación por correo.

## Qué no hace esta app

- No lleva publicidad, analítica ni informes de fallos, y no vende datos.
- No comparte tus proyectos con otras personas.
- Los **proyectos ocultos** no son otro cifrado: quien tenga tu clave los ve.
- No hace respaldos sola: avisa cada semana para que los hagas tú.
- No garantiza disponibilidad. El servicio es gratuito: puede fallar, pausarse o cerrar. Lo de tus equipos sigue funcionando.
- No da espacio ilimitado: cada cuenta tiene 20 MB de datos cifrados, y el servidor, un tope para todos. El administrador puede suspender una cuenta: deja de sincronizar y no se borra nada.

## Menores

Las cuentas son para personas de 16 años o más. La app no está pensada para niñas y niños.

## Cambios en este aviso

El aviso lleva su fecha. Cambia junto con las versiones de la app y cada cambio se anota en la lista de cambios de la versión. El texto vigente es el de la versión que tengas instalada.
