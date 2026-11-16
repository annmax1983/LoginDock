# LoginDock - Páginas de inicio en un clic

[English](../README.md) | [中文](README_zh.md) | Español | [Deutsch](README_de.md) | [日本語](README_ja.md) | [Français](README_fr.md)

Un gestor de marcadores para páginas de inicio de sesión. Guarda cualquier página de acceso con un clic y, al abrirla, deja que **el gestor de contraseñas del propio navegador** rellene las credenciales. LoginDock nunca ve, almacena ni transmite tus contraseñas.

## Novedades clave

- **Guardado con un clic** —— captura la página de inicio actual (título, icono, URL) en tu lista de entradas, desde el popup, el menú contextual o con Alt+Shift+D.
- **Abrir y rellenar** —— al abrir una entrada se enfoca el campo de usuario y aparece el desplegable de contraseñas guardadas del navegador; los sitios con una sola cuenta suelen autocompletarse al cargar.
- **Apertura rápida desde la barra de direcciones** —— escribe `ld` + espacio y luego el nombre del sitio.
- **Reutilizar pestaña abierta** —— opcional: al abrir una entrada se recarga su pestaña existente en lugar de abrir una nueva.
- **Exportar / importar** —— copia tus entradas como JSON y restáuralas en cualquier navegador (gratis).
- **Pro: selección automática de cuenta** —— ratón y teclado simulados eligen tu cuenta del desplegable nativo (Chrome/Edge, el permiso de depurador se declara al instalar). Con calibración por relectura: verifica el usuario elegido y prueba la siguiente posición si el orden del desplegable cambió.
- **Pro: clic de verificación humana** —— un clic de mejor esfuerzo en casillas tipo «No soy un robot». Nunca resuelve CAPTCHAs de imagen.
- **Pro: sincronización entre dispositivos** —— las entradas se mantienen iguales entre dispositivos mediante el almacenamiento de sincronización de tu cuenta del navegador. Solo entradas, nunca contraseñas.
- **Iniciar sesión lo pulsas tú** —— LoginDock nunca envía el formulario por ti.
- **Memoria de cuenta** —— recuerda el último usuario rellenado en cada entrada.

## Gratis vs Pro

| | Gratis | Pro |
|---|---|---|
| Entradas guardadas | 5 | Ilimitadas |
| Abrir + autocompletado nativo | ✅ | ✅ |
| Barra de direcciones / menú contextual / reutilizar pestaña | ✅ | ✅ |
| Exportación e importación JSON | ✅ | ✅ |
| Selección automática de cuenta (con calibración) | — | ✅ |
| Clic en casilla de verificación | — | ✅ |
| Sincronización de entradas entre dispositivos | — | ✅ |

Una clave de licencia activa dos navegadores. Quitar la licencia libera la plaza. La validación se limita a ~cada 2 horas y funciona sin conexión con la licencia en caché; un fallo de validación nunca bloquea funciones.

## Cómo funciona

1. Abre una página de inicio y pulsa **Guardar página de inicio actual** en el popup.
2. Más tarde, pulsa la entrada. LoginDock abre la página y enfoca el campo de acceso.
3. El gestor de contraseñas del navegador ofrece tus cuentas guardadas (o las rellena automáticamente).
4. Con la selección automática Pro activada, LoginDock elige la cuenta en la posición que configuraste (editar entrada → posición de la cuenta), relee el usuario rellenado y prueba la siguiente posición si no coincide con la cuenta recordada.
5. Revisa los campos rellenados y pulsa **Iniciar sesión** tú mismo.

## Privacidad

- Las contraseñas permanecen en el gestor del navegador. LoginDock solo lee de vuelta el **usuario** (para recordar tu última cuenta) y si el rellenado tuvo éxito.
- Entradas y ajustes viven en `chrome.storage.local`. Sin analíticas ni telemetría.
- La sincronización Pro opcional sube **solo entradas** (título, URL, icono, usuario recordado) al almacenamiento de sincronización de tu cuenta del navegador: el mismo canal que Chrome/Edge usan para los marcadores. Las contraseñas nunca entran en el almacenamiento, así que nunca se sincronizan. Al desactivar la sincronización se elimina la copia en la nube.
- Solo hay peticiones de red para activar/validar la licencia contra `api.annmax1983.com`.

## Permisos

| Permiso | Motivo |
|---|---|
| `storage` | Guardar entradas, ajustes y estado de licencia localmente; la sincronización Pro usa el almacenamiento de sincronización del navegador |
| `contextMenus` | La acción «Guardar esta página de inicio en LoginDock» del menú contextual |
| `scripting` + `activeTab` | Inyectar el script de ayuda en la página que guardas y en la que abres desde una entrada |
| Acceso por sitio (opcional) | Se pide para un sitio cada vez, la primera vez que abres una entrada ahí; nunca hay acceso a todos los sitios |
| `debugger` | La selección automática y el clic de verificación Pro necesitan eventos de entrada reales, que solo entrega la interfaz de depuración del navegador. Se declara al instalar; solo se conecta a una pestaña durante la selección y se desconecta al terminar, con un breve aviso de «depuración» mientras tanto. Solo Chrome/Edge. |

## Navegadores compatibles

Chrome y Edge (Manifest V3, Chrome 116+). Soporte para Firefox previsto; las funciones de depurador son solo Chromium por diseño.

## Desarrollo

```bash
npm install        # solo desarrollo: terser
npm test           # node --test (lógica + mocks de la capa de mensajes)
npm run build      # minificar + zip → publish/logindock-v{version}.zip
```

Carga la raíz del repositorio como extensión descomprimida (`chrome://extensions` → modo desarrollador) para probarla.

## Enlaces

- Sitio web: https://annmax1983.com
- Licencia y precios: https://annmax1983.com/checkout?plugin=logindock