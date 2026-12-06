# STORE 1.4.0.8 — plan de validación manual
**Estado inicial:** pendiente de ejecución en Chrome estable. No marcar como aprobado solo por inspección estática.

## Preparación
- Usar un perfil de Chrome limpio o de pruebas.
- Cargar la carpeta descomprimida del ZIP STORE 1.4.0.8 desde chrome://extensions con modo desarrollador.
- Confirmar nombre/versión y distintivo STORE 1.4.0.8.
- Registrar versión de Chrome, sistema operativo y fecha.
- No probar sobre una sesión de navegación importante.

## Matriz de pruebas
| ID | Prueba | Procedimiento | Resultado esperado |
|---|---|---|---|
| P01 | Estado inicial | Instalar en perfil limpio | Protección OFF; no se conceden permisos de host sin decisión del usuario |
| P02 | Permiso por sitio | Activar protección solo para el sitio actual | Chrome solicita permiso para ese sitio; scripts locales se registran después del consentimiento |
| P03 | Denegar permiso | Rechazar la solicitud | No se activa la protección para ese sitio; interfaz explica el estado sin mostrar éxito falso |
| P04 | Permiso global | Elegir acceso para todos los sitios HTTP/HTTPS | Se solicita el permiso amplio y, al concederlo, se registra la protección |
| P05 | Revocar | Revocar acceso desde chrome://extensions | PopOff detecta la falta de permiso y no afirma que la protección sigue activa |
| P06 | Reactivar | Volver a conceder acceso y activar | La protección vuelve a funcionar sin duplicar registros de scripts |
| P07 | OFF | Desactivar protección y navegar | No se aplican acciones de bloqueo ni manejadores webNavigation de protección |
| P08 | Popup legítimo | Probar enlaces/ventanas iniciados por el usuario | No se bloquean ventanas legítimas por una carrera o por estado OFF |
| P09 | Redirect de prueba | Usar una página controlada de redirección no deseada | Se bloquea según la configuración y queda registro saneado |
| P10 | Modo Light | Visitar sitio con recursos CDN y dominio en blacklist | No se bloquean precargas de dominios ajenos a la lista negra |
| P11 | Exportar | Exportar configuración | Se descarga un archivo .popoff legible y válido |
| P12 | Importar | Importar respaldo válido | Se crea respaldo previo; solo se confirma importación después de respuesta positiva del Service Worker |
| P13 | Importación inválida | Importar JSON corrupto y un paquete de listas | Se rechazan con mensaje de error; no se altera configuración |
| P14 | Persistencia | Reiniciar Chrome y revisar opciones | Configuración y listas persisten; estado de protección respeta permisos disponibles |
| P15 | Salud MV3 | Dejar Chrome abierto más de 15 min y revisar service worker | La auditoría local no activa protección inesperadamente ni causa errores |
| P16 | Consola | Revisar errores de service worker, popup y opciones | Sin excepciones no controladas ni rechazos de promesas relevantes |

## Evidencia a guardar
- Capturas de permisos concedidos/denegados/revocados.
- Resultado de exportación e importación (sin compartir respaldos con datos personales).
- Consola del service worker y consola de opciones.
- Sitios de prueba y hora, evitando publicar URL con tokens o parámetros privados.

## Criterio de aprobación
Cada caso debe tener estado PASS/FAIL/BLOCKED, evidencia y observaciones. Los casos de permisos y respaldos son obligatorios. No declarar STORE 1.4.0.8 listo para publicación mientras haya FAIL o BLOCKED.
