# Chrome Web Store — preparación de declaraciones de privacidad
## PopOff STORE 1.4.0.8 — borrador para revisión humana

**Estado:** preparado; no enviado al panel de Chrome Web Store.  
**Paquete de referencia:** STORE 1.4.0.8. No reutilizar estas respuestas para DEV/USER ni para otra versión sin revisar su código.

### Descripción del tratamiento
PopOff procesa localmente direcciones web, eventos de navegación y contexto de páginas/marcos para decidir si debe bloquear ventanas emergentes, redirecciones, pestañas creadas por scripts, solicitudes de red y capas que interfieren con clics. Ese procesamiento es parte de la función principal de protección y ocurre dentro del navegador. La edición STORE no envía al desarrollador el historial, las URL de páginas, las listas personales, la configuración ni el registro.

### Almacenamiento local
- Configuración, listas personales y preferencias: almacenamiento local de la extensión.
- Registro de bloqueos: máximo 80 eventos y retención máxima de 7 días.
- Por defecto, se eliminan valores de consulta y fragmentos de URL antes de guardar el registro. El usuario puede habilitar voluntariamente el registro de URL completa.
- Estado temporal de navegación: almacenamiento de sesión mientras la protección está activa.
- Los respaldos `.popoff` se exportan/importan localmente por acción del usuario.

### Comunicaciones externas
La edición STORE 1.4.0.8 no descarga listas remotas ni código JavaScript remoto. No tiene telemetría, analítica ni publicidad. Los enlaces a sitios externos solo se abren si el usuario los pulsa. Las solicitudes ordinarias necesarias para abrir esos sitios quedan sujetas a las políticas de sus respectivos proveedores.

### Permisos del manifiesto
- `storage`: configuración, listas, preferencias y registro local.
- `activeTab`: acceso temporal a la pestaña activa después de que el usuario abre el popup.
- `webNavigation`: observación de eventos de navegación para protección; los manejadores deben permanecer inactivos cuando la protección está desactivada.
- `declarativeNetRequest`: aplicación de reglas de bloqueo locales.
- `alarms`: auditoría local periódica del estado de protección; no implica contacto con servidores remotos.
- `contentSettings` opcional: solo para la función nativa opcional que el usuario activa y cuando el navegador la admite.
- Acceso opcional a sitios HTTP/HTTPS y permiso `scripting`: se solicitan cuando el usuario decide habilitar la protección para el sitio actual o para todos los sitios; permiten registrar scripts locales incluidos en el paquete.

### Antes de enviar el formulario
1. Abrir el panel de Chrome Web Store y revisar las preguntas/categorías que presenta en la fecha de envío.
2. Responder según el comportamiento real del ZIP exacto que se subirá. No declarar que no existe procesamiento de actividad web: sí existe procesamiento local de URL/navegación para la función principal.
3. Distinguir procesamiento local de recopilación/transmisión al desarrollador. No marcar categorías por intuición; seguir las definiciones del panel y su política vigente.
4. Confirmar que el texto de la ficha, esta política, el manifiesto y el paquete coinciden.
5. Guardar una captura o copia de las respuestas finales junto al registro interno de publicación.

**No afirmar** que Google ya aprobó la extensión, que el formulario está completado o que el tratamiento fue verificado en ejecución. Esas acciones requieren al propietario de la cuenta y pruebas con el paquete final.
