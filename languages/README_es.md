# LoginDock - Gestor de accesos multicuenta

[English](../README.md) | [中文](README_zh.md) | Español | [Deutsch](README_de.md) | [日本語](README_ja.md) | [Français](README_fr.md)

Un gestor de marcadores para páginas de inicio que entiende que un sitio suele tener más de una cuenta. Guarda la página una vez, mantén un perfil por cuenta y abre el que elijas con un clic. El nombre de usuario lo escribe LoginDock; **la contraseña la aporta el gestor de contraseñas de tu navegador**. Nunca ve, guarda ni transmite contraseñas.

## Lo más destacado

- **Un acceso, varios perfiles** — una entrada de GitHub puede tener *Personal*, *Trabajo* y *Cliente* a la vez. Al pulsar una entrada con varios perfiles, se pregunta cuál abrir; un clic después el usuario ya está en el campo.
- **Guardar con un clic** — captura la página actual desde el popup, el menú contextual o con `Alt+Shift+D`. Si vuelves a guardar la misma página con otra cuenta en pantalla, esa cuenta pasa a ser un perfil nuevo.
- **El panel muestra solo este sitio** — al abrirlo solo aparecen los accesos guardados para ese sitio, así una lista larga nunca entierra el que buscas. La fila de totales de abajo (p. ej. *6 accesos · 9 perfiles de cuenta*) abre **Todos los accesos**, donde buscas, renombras y editas cuentas.
- **Abrir y rellenar** — al abrir un perfil se escribe su usuario en el campo de cuenta y se enfoca, así también aparece el desplegable de contraseñas guardadas. Los campos de contraseña nunca se escriben y el formulario nunca se envía por ti.
- **Apertura rápida desde la barra** — escribe `ld` + espacio y luego el nombre del sitio o del perfil.
- **Reutilizar pestañas abiertas** — opcional: abrir una entrada recarga su pestaña existente en lugar de crear otra.
- **Exportar / importar** — exportación JSON; importación desde JSON, CSV (`url, username, label`), una lista de URL o un archivo HTML de marcadores.
- **Pro: hasta 2.000 accesos y 50 perfiles cada uno** — mucho más que los 5 × 1 gratuitos, además de importación masiva sin los límites gratuitos, selección automática de la cuenta en la lista de contraseñas del navegador, un clic en «No soy un robot» y sincronización entre dispositivos.
- **Pro: sincronización entre dispositivos** — accesos y perfiles se mantienen al día mediante el almacenamiento de sincronización de tu cuenta del navegador. Solo nombres, nunca contraseñas, y los borrados se propagan en lugar de volver.
- **El botón de iniciar sesión lo pulsas siempre tú.**

## Gratis vs Pro

| | Gratis | Pro |
|---|---|---|
| Accesos guardados | 5 | Hasta 2.000 |
| Perfiles por acceso | 1 | Hasta 50 |
| Abrir + autocompletado nativo del navegador | ✅ | ✅ |
| Barra de direcciones, guardar con clic derecho, reutilizar pestaña | ✅ | ✅ |
| Exportación JSON | ✅ | ✅ |
| Selección automática en la lista de contraseñas | — | ✅ |
| Un clic en «No soy un robot» | — | ✅ |
| Importación | Hasta el límite gratuito | Masiva, hasta los mismos topes |
| Sincronización entre dispositivos (accesos + perfiles) | — | ✅ |

La versión gratuita es una herramienta real, no una prueba: cinco accesos con una cuenta cada uno siguen siendo gratis y tus datos siempre se pueden exportar. Una clave activa dos navegadores; quitarla libera la plaza. La validación se limita a unas 2 horas y funciona sin conexión con la licencia en caché. Solo un rechazo explícito del servidor de licencias (401/403) retira Pro: un fallo de red o del servidor nunca te deja fuera de tus propios datos.

## Cómo funciona

1. Abre una página de inicio y pulsa **Guardar la página actual** (o clic derecho → guardar, o `Alt+Shift+D`).
2. Abrir un registro es un solo clic: el acceso a sitios se concede al instalar, así que ninguna ventana de permisos se interpone. Después la página se abre y el campo de cuenta queda enfocado.
3. LoginDock escribe el usuario del perfil elegido; el gestor de contraseñas del navegador ofrece la contraseña guardada correspondiente.
4. Revisa los campos y pulsa **Iniciar sesión** tú mismo.

## Privacidad

- Las contraseñas se quedan en el gestor de contraseñas del navegador. LoginDock solo escribe el **nombre de usuario** del perfil que elijas e informa si el campo se rellenó. Nunca lee, guarda ni teclea una contraseña, y solo controla el navegador mediante el depurador durante los segundos de la selección Pro, con eventos reales de ratón y teclado y nunca en el campo de contraseña.
- Los accesos y los ajustes viven en `chrome.storage.local`. Sin analítica, sin telemetría.
- Un campo de «contraseña al descubierto» (un `type=text` cuyo nombre menciona `password`) se trata como campo de contraseña, nunca como campo de cuenta, así que no se puede capturar por error.
- Las URL se normalizan antes de guardarse: se eliminan las credenciales `user:pass@`, los parámetros de sesión o token y los anclajes. Los fragmentos de ruta de SPA como `#/login` se conservan, porque ahí está la página de inicio.
- La sincronización Pro opcional sube **solo accesos y perfiles** (título, URL, icono, etiquetas y usuarios de las cuentas) mediante el almacenamiento de sincronización de tu cuenta del navegador, el mismo canal que Chrome/Edge usan para los marcadores. Las contraseñas nunca entran en el almacenamiento, así que nunca se sincronizan. Apagar la sincronización solo la detiene y deja la copia en la nube intacta; **Eliminar la copia en la nube** la borra explícitamente.
- Las peticiones de red solo existen para activar y validar la licencia contra `api.annmax1983.com`.

## Permisos

| Permiso | Para qué |
|---|---|
| `storage` | Accesos, perfiles, ajustes y estado de licencia en local; la sincronización Pro usa el almacenamiento de sincronización del navegador |
| `contextMenus` | La acción «Guardar esta página de inicio» del clic derecho |
| `scripting` + `activeTab` | Inyectar el script de ayuda en la página que guardas y en una página abierta desde una entrada |
| `debugger` (Pro) | Abrir la lista de contraseñas del navegador, pulsar teclas reales y marcar la casilla de robot; solo conectado durante la selección |
| Acceso a páginas (concedido al instalar) | Concedido al instalar para que un clic nunca pregunte; restringible por sitio en `chrome://extensions` cuando quieras |

Sin permiso `tabs`; el acceso a páginas cubre solo http(s), nunca `file://` ni páginas internas del navegador. `debugger` está declarado, pero solo se conecta durante los segundos de la selección Pro y se desconecta al instante. Tampoco hay script de contenido declarativo: no se ejecuta nada en una página hasta que guardas una de sus URL o abres una entrada que apunte allí.

## Navegadores compatibles

Chrome y Edge (Manifest V3, Chrome 116+), además de una compilación aparte para Firefox (140+) en Firefox Add-ons. Ambas usan el mismo formato de entradas, así que una exportación JSON de una se importa en la otra. Las dos funciones que dependen de la entrada de confianza de Chrome — seleccionar la cuenta automáticamente y el clic en la casilla de verificación — solo existen en Chrome/Edge; en Firefox eliges la cuenta en el desplegable del propio navegador.

## Desarrollo

```bash
npm install        # solo dependencia de desarrollo: terser
npm test           # node --test (funciones puras + mocks de la capa de mensajes)
npm run build      # minificar + comprimir → publish/logindock-v{version}.zip
npm run icons      # regenerar icons/*.png (y assets/icon-master.png)
```

Carga la raíz del repositorio como extensión sin empaquetar en `chrome://extensions` con el modo de desarrollador activado.

## Formato de almacenamiento

Las entradas se guardan en `ld_entries` con esquema v2:

```js
{
  id, url, title, favicon,
  accounts: [{ id, username, label, slot, added, lastUsed, updatedAt, deletedAt }],
  defaultAccountId, added, updatedAt, lastUsed, deletedAt
}
```

Los registros v1 (`username` + `accountIndex` en la entrada) se migran en la primera lectura a una entrada con un solo perfil, así que una actualización nunca pierde un nombre recordado. Los borrados son lápidas (`deletedAt`) que se conservan 90 días para que se propaguen por la sincronización en lugar de ser resubidos por otro dispositivo.

## Enlaces

- Sitio web: https://annmax1983.com
- Código fuente: https://gitee.com/annmax1983/LoginDock
- Licencia y precios: https://annmax1983.com/checkout?plugin=logindock
