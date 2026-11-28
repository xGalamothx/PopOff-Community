# PopOff — Privacy Policy / Política de privacidad

**Effective date / Fecha de entrada en vigor: 27 November 2026**  
**Developer / Desarrollador: Carlos Arredondo**

## English

### What PopOff does
PopOff helps block unwanted pop-up windows, forced redirects, script-opened tabs, unwanted network requests, and overlays that interfere with clicks. To provide these user-facing protections, the extension processes website addresses, navigation events, and page/frame context in the browser.

### Data processed locally
- Website addresses and navigation signals are processed locally to decide whether a navigation, popup, frame, or request should be blocked.
- Extension settings, personal allowlists/blocklists, downloaded list packages, and the blocking log are stored in the browser's local extension storage.
- The blocking log stores up to 80 events. By default, URL query parameters and fragments are removed before saving. If the user enables **Save the full URL in the log**, the full URL (up to the extension's internal length limit) may be stored locally.
- Temporary tab and navigation state is stored in session storage and is used for protection decisions.

### Data sharing and network requests
PopOff does not send browsing history, page addresses, personal lists, settings, or the blocking log to the developer or to analytics/advertising services. It does not include telemetry, advertising, or analytics.

The list updater makes HTTPS GET requests to the public `raw.githubusercontent.com/xGalamothx/popoff-lists` repository to retrieve a public index and signed list packages. GitHub may receive ordinary connection metadata required to serve those requests, such as the user's IP address, request time, and standard HTTP metadata. PopOff does not attach browsing history, personal lists, settings, or log contents to these requests. Downloaded list packages are checked for format, size, SHA-256 integrity, and publisher signature before being applied.

The extension also contains links to the PopOff project page and Ko-fi. Those sites are opened only when the user clicks the links; their own privacy practices then apply.

### Permissions
- **storage** — saves settings, lists, the local log, and temporary session state.
- **webNavigation** — observes navigation events needed to identify unwanted redirects and script-opened tabs.
- **declarativeNetRequest** — applies network blocking rules for the extension's protection features.
- **alarms** — schedules periodic checks for public list updates.
- **`<all_urls>` host access** — allows the protections and content scripts to operate across websites and frames, which is the extension's stated purpose. Website/navigation data is processed locally for those protections.
- **optional `contentSettings`** — requested only after the user enables the optional native popup/notification blocking feature. It applies rules for the user's configured protected sites.

### User controls and retention
The user can disable the local blocking log, clear it from the extension interface, or enable/disable full URL logging. The extension keeps at most 80 log events. Extension settings and lists remain in the browser's local extension storage until changed or removed by the user or browser. Temporary navigation state is session-scoped.

### Changes and contact
This policy may be updated if PopOff's data practices change. For privacy questions or requests, contact the developer through the PopOff Community repository: https://github.com/xGalamothx/PopOff-Community/issues

## Español

### Qué hace PopOff
PopOff ayuda a bloquear ventanas emergentes no deseadas, redirecciones forzadas, pestañas abiertas mediante scripts, solicitudes de red no deseadas y capas que interfieren con los clics. Para ofrecer estas protecciones visibles para el usuario, la extensión procesa direcciones web, eventos de navegación y contexto de páginas/marcos dentro del navegador.

### Datos procesados localmente
- Las direcciones web y las señales de navegación se procesan localmente para decidir si debe bloquearse una navegación, ventana emergente, marco o solicitud.
- Los ajustes, las listas blancas/negras personales, los paquetes de listas descargados y el registro de bloqueos se guardan en el almacenamiento local de la extensión del navegador.
- El registro conserva hasta 80 eventos. De forma predeterminada, elimina los parámetros y fragmentos de las direcciones antes de guardarlas. Si el usuario activa **Guardar la URL completa en el registro**, la dirección completa (hasta el límite interno de longitud de la extensión) puede guardarse localmente.
- El estado temporal de pestañas y navegación se guarda en el almacenamiento de sesión y se utiliza para tomar decisiones de protección.

### Compartición de datos y solicitudes de red
PopOff no envía el historial de navegación, las direcciones de las páginas, las listas personales, los ajustes ni el registro al desarrollador ni a servicios de analítica o publicidad. No incluye telemetría, anuncios ni analítica.

El actualizador de listas realiza solicitudes HTTPS GET al repositorio público `raw.githubusercontent.com/xGalamothx/popoff-lists` para obtener un índice público y paquetes de listas firmados. GitHub puede recibir metadatos normales necesarios para atender esas solicitudes, como la dirección IP del usuario, la hora de la solicitud y metadatos HTTP estándar. PopOff no adjunta el historial, las listas personales, los ajustes ni el contenido del registro a esas solicitudes. Antes de aplicarlos, los paquetes descargados se comprueban en formato, tamaño, integridad SHA-256 y firma del publicador.

La extensión también incluye enlaces a la página del proyecto PopOff y a Ko-fi. Esos sitios solo se abren cuando el usuario pulsa los enlaces; a partir de ahí se aplican sus propias prácticas de privacidad.

### Permisos
- **storage** — guarda ajustes, listas, el registro local y el estado temporal de sesión.
- **webNavigation** — observa los eventos de navegación necesarios para identificar redirecciones no deseadas y pestañas abiertas mediante scripts.
- **declarativeNetRequest** — aplica reglas de bloqueo de red para las funciones de protección.
- **alarms** — programa comprobaciones periódicas de actualizaciones de listas públicas.
- **Acceso de host `<all_urls>`** — permite que las protecciones y los scripts de contenido funcionen en distintos sitios web y marcos, que es el propósito declarado de la extensión. Los datos de páginas y navegación se procesan localmente para esas protecciones.
- **`contentSettings` opcional** — solo se solicita después de que el usuario active la función opcional de bloqueo nativo de ventanas emergentes/notificaciones. Aplica reglas a los sitios protegidos configurados por el usuario.

### Controles del usuario y conservación
El usuario puede desactivar el registro local, vaciarlo desde la interfaz de la extensión o activar/desactivar el registro de URL completas. La extensión conserva como máximo 80 eventos en el registro. Los ajustes y las listas permanecen en el almacenamiento local de la extensión hasta que el usuario o el navegador los cambie o elimine. El estado temporal de navegación se limita a la sesión.

### Cambios y contacto
Esta política puede actualizarse si cambian las prácticas de datos de PopOff. Para preguntas o solicitudes de privacidad, contacta al desarrollador mediante el repositorio PopOff Community: https://github.com/xGalamothx/PopOff-Community/issues
