# Problema Resuelto — Changelog

Historial de versiones de la app de gestión de clases, planilla docente y pagos de **Problema Resuelto**.
Las versiones van de la más antigua a la más nueva.

| Versión | Categoría | Fase |
| --- | --- | --- |
| [0.1](#versión-01--concept-planning-old) | Concept, Planning | Old |
| [1.0](#versión-10--opening-internal-major-old) | Opening, internal, Major | Old |
| [1.2](#versión-12--rework--hardening-major-old) | Rework & Hardening, Major | Old |
| [1.3](#versión-13--update-major-old) | Update, Major | Old |
| [1.3.1](#versión-131--hotfix-minor-old) | Hotfix, Minor | Old |
| [1.4](#versión-14--opening-public-old) | Opening, public | Old |
| [1.5](#versión-15--update-rework--hotfixes-major-old) | Update, Rework & Hotfixes, Major | Old |
| [1.5.1](#versión-151--update--hotfix-minor-superseded) | Update & Hotfix, Minor | Superseded |
| [1.5.11](#versión-1511--update--hotfix-minor-old) | Update & Hotfix, Minor | Old |
| [1.5.2](#versión-152--update-minor-old) | Update, Minor | Old |
| [1.5.3](#versión-153--hotfix-minor-old) | Hotfix, Minor | Old |
| [1.6](#versión-16--update--rework-major-superseded) | Update & Rework, Major | Superseded |
| [1.6.1](#versión-161--update-minor-old) | Update, Minor | Old |
| [1.6.2](#versión-162--hotfix-minor-old) | Hotfix, Minor | Old |
| [1.7](#versión-17--update-major-old) | Update, Major | Old |
| [1.7.1](#versión-171--hotfix-minor-old) | Hotfix, Minor | Old |
| [1.7.2](#versión-172--update-minor-old) | Update, Minor | Old |
| [1.8](#versión-18--update--rework-major-old) | Update & Rework, Major | Old |
| [1.8.1](#versión-181--hotfix-minor-critical-old) | Hotfix, Minor, Critical | Old |
| [1.9](#versión-19--update--hardening-major-old) | Update & Hardening, Major | Old |
| [1.9.1](#versión-191--update--hardening-minor-old) | Update & Hardening, Minor | Old |
| [1.9.2](#versión-192--hotfix-minor-old) | Hotfix, Minor | Old |
| [1.10](#versión-110--update--rework-major-superseded) | Update & Rework, Major | Superseded |
| [1.10.1](#versión-1101--update-minor-old) | Update, Minor | Old |
| [1.10.2](#versión-1102--hotfix--rework-major-old) | Hotfix & Rework, Major | Old |
| [1.10.3](#versión-1103--rework-minor-active) | Rework, Minor | Active |
| [1.10.x](#versión-110x--hotfix-minor-standby) | Hotfix, Minor | Standby |
| [Futuro](#futuro--update-major-backlog) | Update, Major | Backlog |

## Leyenda

**Estructura del título:** `Versión X.Y.Z — Categoría, Alcance, Prioridad, Apunte (Fase)`

| Parte | Qué indica | Ejemplos |
| --- | --- | --- |
| **Versión** | `X` entregas principales · `Y` mejoras del sistema · `Z` parches puntuales o la segunda parte de una versión grande. Después de `1.9` sigue `1.10`, no `2.0`. `X.Y.x` (por ejemplo `1.10.x`) reserva los parches de emergencia de la versión activa y se mueve después de cada versión nueva. | `1.5.3`, `1.10` |
| **Categoría** | Tipo de lanzamiento | Concept, Opening, Update, Rework, Hardening (refuerzo de seguridad y estabilidad), Hotfix |
| **Alcance** | Magnitud del ajuste | Major, Minor |
| **Prioridad** | Urgencia, si hace falta | Critical, High, Low |
| **Apunte** | Nota complementaria (en español) | — |

### Fases

| Fase | Significado |
| --- | --- |
| **Active** | Edición desplegada en producción y operativa. |
| **In progress** | Siguiente versión inmediata: en planificación o en desarrollo. |
| **Planning** | Versión posterior ya registrada, en espera hasta que termine la anterior. |
| **Backlog** | Idea registrada sin fecha; se hará cuando el negocio la necesite. |
| **Standby** | Reservada para emergencias: solo se publica si aparece un bug o hace falta un hotfix. |
| **Test** | Disponible para validación y control de calidad. |
| **Old** | Versión previa, discontinuada tras completar su ciclo. |
| **Superseded** | Intento de despliegue sustituido por una variante corregida. |
| **Depured** | Removida por completo del entorno. |

> [!NOTE]
> Las versiones **0.1 a 1.3.1** se reconstruyeron a partir del código y de las pruebas de la app. No hubo un recuento exacto ni un log exacto de las acciones, se sacó en base a las distintas builds con fallos.

---

## Versión 0.1 — Concept, Planning (Old)

*Apunte: idea y planificación; todavía sin código publicado.*

### La idea
- **Problema:** la agencia llevaba la programación de clases, las horas de cada profesor y los pagos a mano, en chats y hojas sueltas.
- **Objetivo:** una sola app interna donde Administración programe las clases, los profesores las reporten y la planilla y los cobros salgan solos.

### Decisiones de base
- **Plataforma:** Google Apps Script + Google Sheets. Sin servidores propios ni costo mensual; la hoja de cálculo es la base de datos.
- **Roles:** `Administración` (control total) y `Profesor` (solo lo suyo).
- **Tarifas por hora:**

  | | Presencial | Virtual |
  | --- | --- | --- |
  | Cliente | `S/ 60` | `S/ 50` |
  | Profesor | `S/ 35` | `S/ 25` |

- **Reglas del negocio:**
  - las clases duran mínimo 1 hora, en bloques de 30 minutos;
  - la semana va de lunes a domingo y la planilla se paga los domingos;
  - zona horaria de Lima, Perú, y moneda en soles;
  - los papás coordinan con Administración, no con el profesor.
- **Marca:** verde `#51A795`, amarillo `#F7C63E` y verde oscuro `#144148`; lema «Entendemos el problema, buscamos la solución».

---

## Versión 1.0 — Opening, internal, Major (Old)

*Apunte: primera versión funcional, de uso interno.*

### Base de la app
- **Origen:** el primer código se generó con Gemini y desde aquí se fue corrigiendo y ampliando.
- **Base de datos:** la app crea sola las hojas que necesita (`Usuarios`, `Alumnos`, `Paquetes`, `Clases`, `Pagos_Clientes`, `Pagos_Profesores` y otras) con sus columnas.
- **Inicio de sesión:** usuario y contraseña por persona; cada rol ve su propia app.

### Funciones
- **Programación de clases:** alumno, profesor, modalidad, tipo (prepagada o regular), fecha, hora y duración, con detección de cruces de horario.
- **Calendario semanal** con las clases de cada día.
- **Reporte de clase:** realizada, no realizada, reprogramada o cancelación tardía.
- **Planilla semanal docente:** horas dictadas y remuneración de cada profesor.
- **Paquetes de horas** y **pagos de clientes**; las clases prepagadas se descuentan del paquete y lo que excede se cobra a precio regular.

---

## Versión 1.2 — Rework & Hardening, Major (Old)

*Apunte: rediseño completo y una auditoría de seguridad del servidor.*

### Rediseño visual
- **Inicio de sesión:** tarjeta en dos partes, con un panel verde de marca a la izquierda y el formulario a la derecha.
- **Navegación:** pestañas en forma de píldora.
- **Reporte de clase:** tres opciones grandes (realizada, no realizada, reprogramada), selector de duración con `−` y `+`, y el honorario calculado en vivo.
- **Modalidad:** se elige con tarjetas en lugar de una lista.
- **Celular:** todas las pantallas se adaptan a pantallas pequeñas.

### Reglas del negocio
- **Tiempo adicional:** el profesor lo pide en bloques de 30 min, confirma que lo acordó con el padre y Administración lo aprueba; se cobra aparte a precio regular.
- **Cancelación tardía:** el profesor puede pedir que se le pague; Administración aprueba o rechaza.
- **Semana pagada:** una vez pagada, el profesor ya no puede cambiar sus reportes de esa semana.
- **Deshacer:** Administración puede devolver una clase a «Programada»; al deshacer una reprogramación se borra la clase nueva.
- **Programar más rápido:** sugiere el profesor asignado al alumno, el tipo regular si no tiene paquete y copia la modalidad y duración de su última clase.

### Seguridad
- **Sesiones firmadas** que caducan y se cierran si cambia la contraseña.
- **Contraseñas** con un formato de cifrado más seguro (v2); las antiguas se actualizan solas al iniciar sesión.
- **Bloqueo** tras 8 intentos fallidos de inicio de sesión.
- **Permisos en el servidor:** un profesor no recibe finanzas, usuarios, alumnos ni precios de clientes, y no puede llamar funciones de Administración aunque lo intente desde el navegador.
- **Sin duplicados:** un doble clic no registra dos veces el mismo pago o clase.
- **Escrituras ordenadas:** dos personas guardando a la vez no se pisan.

<details>
<summary>Notas técnicas</summary>

- Funciones de apoyo del servidor: `verifyToken_`, `requireAdmin_`, `withLock_`, `yaProcesado_` y `err_` / `toUserError_` para mensajes claros.
- Los logos subidos se validan antes de guardarse, y `instalar()` llamado desde la web no devuelve contraseñas.

</details>

---

## Versión 1.3 — Update, Major (Old)

*Apunte: comunicación interna y control del negocio.*

### Chat interno
- **Conversaciones** directas y en grupo, con indicador de no leídos en el menú.
- **Presencia:** «en línea» o «visto hace X min».
- **Leído:** ✓✓ cuando la otra persona vio el mensaje.
- **Privacidad:** nadie puede abrir un chat del que no forma parte.

### Panel y avisos
- **Panel de inicio** para Administración con indicadores del mes y «Clases por confirmar».
- **Campana de notificaciones** con contador. Avisa, por ejemplo, de pagos de clientes pendientes, de la planilla docente sin pagar y del pago por administración del mes; cada aviso lleva a su pestaña.

### Gestión
- **Ingresos y egresos** del mes, incluido el pago por administración.
- **Usuarios y staff:** sugiere el usuario `nombre.apellido`, permite inhabilitar el acceso sin borrar a la persona y oculta a quien se elimina.
- **Alumnos con historial:** al eliminarlos se ocultan y se conserva su historial; sus clases futuras se eliminan.
- **Logotipo:** Administración puede subir el logo de la agencia.

### Detalles
- **Mascota** de la agencia, **sonidos** opcionales y **confeti** al confirmar pagos.

---

## Versión 1.3.1 — Hotfix, Minor (Old)

*Apunte: soporte completo para el rol doble.*

### Rol «Administración y Profesor»
- **Problema:** una persona que administra y también dicta clases no podía usar las dos funciones a la vez.
- **Solución:**
  - el rol doble se puede guardar en «Usuarios y staff»;
  - aparece como profesor al programar clases y en la planilla semanal;
  - tiene todas las pestañas de Administración más «Mis clases», que muestra solo sus propias clases para reportarlas.

---

## Versión 1.4 — Opening, public (Old)

*Apunte: primera versión abierta al público.*

### Corrección: pantalla en blanco al iniciar sesión
- **Problema:** al publicar, Google Apps Script borra los comentarios del código (lo que va entre `/*` y `*/`). En el formulario del logo había un `accept="image/*"`, y Google tomó ese `/*` como el inicio de un comentario. Borró parte del código y la página dejó de funcionar: no aparecían el logo, los muñequitos ni el chat, y al pulsar «Ingresar» la pantalla quedaba en blanco.
- **Solución:** se reemplazó por la lista de formatos permitidos, y se ajustaron otras 3 líneas que podían causar el mismo error.

  ```diff
  - <input type="file" accept="image/*">
  + <input type="file" accept="image/png,image/jpeg,image/webp,image/gif">
  ```

> [!WARNING]
> Regla desde esta versión: el código de la app nunca debe tener `/*`, `*/` ni `//` dentro de textos, porque Google los borra al publicar.

### Nueva función: perfil obligatorio del profesor
- **Pantalla «Mi perfil»:**
  - pide nombre, correo, celular y método de pago (Yape, Plin o Transferencia);
  - según el método, muestra los campos de billetera (número y titular) o los del banco (banco, cuenta, CCI y titular);
  - la autorización de uso de datos es obligatoria.
- **Validaciones** (en pantalla y en el servidor):

  | Dato | Regla |
  | --- | --- |
  | Celular, Yape y Plin | 9 dígitos que empiezan con 9 |
  | CCI | 20 dígitos |
  | Cuenta | de 8 a 20 dígitos |
  | Correo | formato válido |

- **Bloqueo:**
  - un usuario con rol «Profesor» y el perfil incompleto solo ve «Mi perfil»; el servidor no le entrega clases ni pagos;
  - «Administración y Profesor» no queda bloqueado; solo recibe un aviso en la campana.
- **Historial:** cada cambio en los datos de pago queda registrado con el valor anterior, el nuevo y quién lo cambió.
- **Quién ve los datos bancarios:** Administración, en «Datos de pago de los profesores», y el propio profesor.

<details>
<summary>Hojas nuevas</summary>

- `Profes_Perfil`: `ID_Profe`, `Nombre`, `Correo`, `Celular`, `Metodo`, `NumeroBilletera`, `Titular`, `Banco`, `Cuenta`, `CCI`, `AutorizaDatos`, `PerfilCompleto`, `ActualizadoEl`.
- `Historial_Perfil`: `Fecha`, `ID_Profe`, `Campo`, `ValorAnterior`, `ValorNuevo`, `CambiadoPor`.

</details>

### Nueva función: pagos con comprobante y constancia PDF
- **Estados:** `Registrado`, `Pendiente de verificación`, `Verificado` y `Observado`.
- **Pestañas nuevas:**
  - «Comprobantes», para Administración: todos los pagos en ambas direcciones, con filtros por tipo y estado;
  - «Mis pagos», para el profesor: solo los suyos.
- **Comprobante:** una foto (JPG, PNG o WEBP, que se comprime automáticamente) o un PDF de hasta 8 MB. Se guarda en una carpeta privada de Drive; en la hoja queda solo el enlace.
- **Quién verifica:**
  - los cobros a clientes los verifica Administración;
  - los pagos a profesores los confirma el propio profesor con «Recibido», o con «Observado» y un motivo obligatorio. Administración no puede confirmarlos por él.
- **Datos copiados:** al registrar un pago a un profesor, se copian su método y su número desde su perfil.
- **Constancia:** cuando el pago queda «Verificado», se genera un PDF desde una plantilla de Google Docs, con el título «Constancia de pago» y la nota «No es un comprobante de pago tributario». Se guarda en Drive y se envía por correo:
  - en pagos a profesores, al correo del profesor, con copia a la empresa;
  - en cobros, al correo del cliente que se escribe en ese momento (no se guarda) o, si se deja vacío, al de la empresa.
- **Reglas:**
  - un pago verificado ya no se puede cambiar;
  - un pago observado vuelve a «Pendiente de verificación» al subir otro comprobante;
  - si el monto del pago original cambia después, se muestra un aviso.

<details>
<summary>Hoja nueva</summary>

- `Pagos_Comprobantes`: `ID_Pago`, `Tipo` (`Cobro` o `PagoProfe`), `ID_Persona`, `Concepto`, `Monto_PEN`, `Fecha`, `Metodo`, `DestinoPago`, `NumOperacion`, `ComprobanteURL`, `Estado`, `MotivoObservacion`, `RegistradoPor`, `VerificadoPor`, `VerificadoEl`.

</details>

### Nueva función: ubicación de cada alumno
- **Ficha del alumno:** apartado nuevo «Ubicación», antes de los paquetes, sin cambiar lo que ya se mostraba.
  - distrito en lista desplegable: los 43 de Lima, los 7 del Callao y «Otro»;
  - dirección y referencia opcional;
  - solo lo edita Administración.
- **Profesores:** ven la dirección dentro de sus clases con ese alumno. El servidor rechaza a cualquier profesor que no tenga clases con él.
- **Extra:** botón «Abrir en Google Maps».

<details>
<summary>Hoja nueva</summary>

- `Alumnos_Ubicacion`: `ID_Alumno`, `Distrito`, `Direccion`, `Referencia`, `ActualizadoEl`. No se agregaron columnas a la hoja `Alumnos`.

</details>

### Notas técnicas
- Todo lo nuevo está en archivos aparte: `nuevo_modulos.gs` y `nuevo_ui.html`.
- `Index.html` recibió 6 líneas agregadas y `Codigo.gs` 1 línea; no se modificó ni borró nada existente.
- Al instalar se ejecutó una vez `nuevo_autorizar` para dar los permisos de Drive, Docs y Gmail.
- **Pruebas:** 57 de las funciones nuevas y 77 de regresión, todas aprobadas.

---

## Versión 1.5 — Update, Rework & Hotfixes, Major (Old)

*Apunte: tiempo extra sin tope, clases recurrentes, rol Developer y modo oscuro.*

### Tiempo adicional sin tope
- **Cambio:** se quitan los límites de +2 h para el profesor y +4 h para Administración. No estaban en la documentación original: el de 2 h venía del código de Gemini y el de 4 h se agregó después.
- **Se mantiene:**
  - los bloques de 30 minutos;
  - la aprobación de Administración;
  - la casilla «Confirmo que el tiempo adicional fue solicitado o acordado con el padre o responsable», con su texto original;
  - la observación;
  - que la clase termine el mismo día.

### Nueva función: clases recurrentes
- **Dónde:** casilla «Repetir cada semana» en «+ Programar clase». Solo Administración programa clases.
- **Varios días por serie:**
  - cada día tiene su propia hora, duración y modalidad (por ejemplo, martes 16:00 presencial 1 h y jueves 18:00 virtual 1 h 30);
  - se pueden agregar o quitar días;
  - alumno, profesor y tipo de contratación se comparten en toda la serie.
- **Cómo termina** (se elige una opción): en una fecha, después de un número de sesiones o al agotar las horas del paquete.
- **Vista previa antes de guardar:** cuántas sesiones se crearán y entre qué fechas, y la lista de cruces con «Saltar esas fechas» o «Cancelar».
- **Sesiones:** cada una es una clase normal; se reporta, se paga y se descuenta del paquete por separado.
- **Editar o eliminar una sesión de una serie:** solo esta sesión (incluido cambiar de presencial a virtual), esta y las siguientes, o toda la serie (solo las pendientes).
- **Reglas:** las sesiones ya reportadas o pagadas nunca se modifican al editar la serie.

> [!NOTE]
> «Después de N sesiones» cuenta solo las fechas sin cruce: si se salta una fecha, la serie se alarga para llegar a N. Una serie tiene como máximo 150 sesiones y dura hasta un año.

### Reprogramación directa del profesor
- **Cambio:** el profesor elige la nueva fecha y hora en el mismo reporte; al confirmar, la clase nueva se crea sin aprobación de Administración.
- **Reglas:** misma duración y modalidad, revisión de cruces y sin fechas pasadas.
- **Reemplaza** el aviso planeado de «Administración asignará la nueva fecha».

### Nuevo rol: Developer
- **Combinable** con Profesor, Administración o Administración + Profesor. Administración puede sumarse o quitarse el rol Developer, pero nadie cambia su propio rol base.
- **Crédito:** el propio rol «Developer»; no se agrega ninguna línea en pantalla.
- **Con datos reales:**
  - ve lo mismo que un profesor: sus clases, planilla, pagos, perfil, chat y Equipo;
  - además tiene la pestaña «Developer», con el logotipo y la configuración de la app;
  - no ve ninguna pestaña de Administración.
- **Permisos:** no modifica datos reales del negocio, salvo su propio perfil de profesor; la campana solo le muestra sus avisos de profesor; todos los bloqueos se aplican en el servidor.
- **Modo prueba:**
  - un interruptor lo pasa a una hoja aparte con datos inventados, donde ve todas las pestañas y puede hacer cualquier acción;
  - la hoja de prueba nunca copia datos reales; los correos no se envían y los archivos van a una carpeta de pruebas;
  - una franja fija dice «MODO PRUEBA – estos datos no son reales»;
  - botón para reiniciar los datos de prueba.
- **Acceso de soporte:**
  - Administración lo activa desde «Usuarios y staff» por 1, 2 o 4 horas;
  - durante ese tiempo el developer ve las pestañas de Administración con datos reales, solo en modo lectura;
  - queda registrado quién lo activó, cuándo, por cuánto tiempo y el primer ingreso del developer, y se apaga solo.

> [!IMPORTANT]
> El control aplica dentro de la app y se basa en la confianza dada al developer.

### Nueva pestaña «Equipo» para profesores
- **Qué muestra:** lista de solo lectura del personal, con nombre, rol, cursos y niveles, estado en línea o «visto hace X min» y un botón de chat.
- **Contacto:** celular y correo solo si la persona lo permitió en «Mi perfil».
- **No muestra:** el usuario de inicio de sesión, la calificación interna, el estado de la cuenta ni los datos bancarios.

### Privacidad de contacto en «Mi perfil»
- **Dos casillas independientes:** «Mostrar mi celular a los demás profesores» y «Mostrar mi correo a los demás profesores».
- **Nota debajo:** «Administración siempre puede ver estos datos».
- **Autorización:** el texto de autorización de datos se ajustó para que coincida.

### Rework visual

| Elemento | Antes | Después |
| --- | --- | --- |
| Fondo («blanco nube») | `#F6F8F7` | `#EEF3F1` |
| Tarjetas y paneles | `#FFFFFF` | `#F8FAF9` |
| Relleno de botones | `#51A795` (2.87 : 1) | `#2E7D6E` (4.9 : 1) |
| Texto secundario | `#64748B` (4.46 : 1) | `#4F5B6B` |

- **Contraste:** WCAG pide como mínimo 4.5 : 1 para texto; `#51A795` se queda para bordes, detalles y la marca.
- **Mascota en momentos clave:**

  | Pose | Dónde aparece |
  | --- | --- |
  | Saludo | Inicio de sesión y «Mi perfil» incompleto |
  | Escribiendo | «Mi perfil» completo y chat sin conversación abierta |
  | Pensando | Avisos y errores |
  | Celular | Chat sin conversaciones |
  | Estrella | «Todo al día» |
  | Celebrando | Pago confirmado y perfil completado |
  | Libros | Listas de alumnos vacías |
  | Señalando | Listas de profesores y pagos vacías |

- **Animaciones** de 150 a 250 ms al cambiar de pestaña, abrir ventanas y presionar botones, con barras de carga que tienen la forma del contenido. Se desactivan si el dispositivo tiene «reducir movimiento».

### Modo oscuro

| Elemento | Color |
| --- | --- |
| Fondo | `#262624` |
| Tarjetas | `#30302E` |
| Texto | `#E8E6E1` |
| Texto secundario | `#A8A6A0` |
| Verde principal | `#6CC0AE` |

- **Sin negro puro:** evita la halación (el texto parece brillar sobre el negro) y la fatiga visual.
- **Activación:** sigue la configuración del dispositivo y tiene un botón ☀️ / 🌙 en el encabezado; la elección se recuerda en cada dispositivo.
- **Logo:** se mantiene dentro de su recuadro claro.

### Bugfixes
- **Aviso de cruce falso al programar:** al guardar una clase, el formulario se recargaba con los mismos datos, detectaba un «cruce» con la clase recién creada y bloqueaba el botón.
  - tras guardar, la fecha pasa al mismo día de la semana siguiente;
  - el aviso de cruce muestra la fecha de la otra clase;
  - el cruce se vuelve a revisar al pulsar «Guardar».

### Notas técnicas
- `APP_VERSION` en `Codigo.gs` pasa de `'3.0'` a `'1.5'`; desde ahora cada versión pública lleva su número.
- Al publicar, la app revisa una sola vez que existan todas las hojas y columnas, y luego sigue normal.

<details>
<summary>Archivos y hojas nuevas</summary>

- Archivos: `nuevo_series.gs`, `nuevo_roles.gs` y `nuevo_v15.html`.
- Hojas: `Series`, `Series_Clases` y `Soporte_Log`.
- Columnas nuevas: `developer` en `Usuarios`; `CompartirCelular` y `CompartirCorreo` en `Profes_Perfil`.
- **Pruebas:** 207 aprobadas (regresión más 72 nuevas).

</details>

---

## Versión 1.5.1 — Update & Hotfix, Minor (Superseded)

*Apunte: paquetes mixtos, «Mis alumnos», carga semanal y programación de la agencia. Reemplazada por la 1.5.11 antes de publicarse.*

### Paquetes mixtos
- **Nuevo:** modalidad `Mixta` en «Vender paquete», con clases y duración propias para la parte presencial y para la virtual.
- **Funcionamiento:** son dos bolsas en un solo paquete. Cada clase gasta las horas de su modalidad, y el precio regular suma ambas partes (`S/ 60`/h presencial + `S/ 50`/h virtual).

### Hotfix — Alumnos sin «Saldo»
- **Cambio:** la columna ahora se llama «Estado de pago» y muestra «Pago pendiente» (con el monto) o «Al día». La ficha del alumno y las alertas dicen «Pago pendiente».

### Mis alumnos (profesores)
- **Nuevo:** pestaña de solo lectura que muestra, por cada alumno: colegio, nivel y materias; próxima clase; horas y clases dictadas; sesiones futuras presenciales y virtuales; horas que le quedan del paquete, y dirección.
- **Privacidad:** no muestra datos del apoderado ni nada de dinero.

### Carga semanal en «Mis clases»
- **Nuevo:** color en el borde del calendario según las horas de la semana: verde hasta 5 h, amarillo de más de 5 h a 10 h, rojo más de 10 h.

### Programación de la agencia (profesores)
- **Nuevo:** botón «Mis clases / Toda la agencia» con filtro por profesor.
- **Privacidad:** de las clases de otros profes solo llegan el nombre del profe, el día, la hora y la modalidad. El alumno, la materia, las notas y los montos no salen del servidor, y esas tarjetas no tienen botones.

### Notas técnicas
- `APP_VERSION` pasa de `1.5` a `1.5.1`.
- Columnas nuevas en `Paquetes`: `horas_presencial`, `horas_virtual`, `clases_presencial` y `clases_virtual`.

---

## Versión 1.5.11 — Update & Hotfix, Minor (Old)

*Apunte: reemplaza a la 1.5.1 e incluye todo lo de ella; semáforo más estricto y formularios más simples.*

### Semáforo de carga
- **Cambio:** límites fijos de `4 h` y `8 h`.

  | Color | Horas de clase en la semana |
  | --- | --- |
  | 🟢 Verde | hasta 4 h |
  | 🟡 Amarillo | más de 4 h hasta 8 h |
  | 🔴 Rojo | más de 8 h |

- **Nuevo:** el nombre de cada profe lleva el color de su carga semanal en Programación general, Planilla semanal y «Toda la agencia», con leyenda.

### Alumnos
- **Cambio:** un solo campo «Nombre y apellido» en lugar de «Nombres» y «Apellidos».
- **Textos:** «Apoderado» y «Celular del apoderado»; solo el nombre es obligatorio.

### Reporte de clase
- **Cambio:** las notas son opcionales y la etiqueta se adapta a lo que pasó con la clase («Temas trabajados», «Motivo del cambio», «Motivo»).
- **Se mantiene:** el motivo es obligatorio al pedir tiempo adicional o pago por cancelación tardía, porque Administración tiene que aprobarlos.

### Paquetes mixtos
- **Nuevo:** casilla «Ingresar solo las horas de cada modalidad». Sin marcar se usa clases × duración; marcada se escriben directamente las horas presenciales y virtuales.

### Notas técnicas
- En el código, `APP_VERSION` quedó como `1.5.11` (número interno anterior a la renumeración).
- Los alumnos nuevos guardan el nombre completo en la columna `nombres`, y `apellidos` queda vacía.

---

## Versión 1.5.2 — Update, Minor (Old)

*Apunte: el changelog se publica en GitHub y la app lo muestra.*

### Changelog en la app
- **Nuevo:** botón «Changelog» en el encabezado y enlace «Novedades de la app» en el inicio de sesión.
- **Fuente:** la app lee este archivo directamente desde GitHub. Cada push del changelog se ve en la app en unos 5 minutos, sin cambiar el código.
- **Formato:** títulos, tablas, avisos, código, secciones desplegables y fases con color; botón «Ir a la versión actual».
- **Sin conexión con GitHub:** muestra un aviso con el enlace para abrirlo directamente.

### Repositorio
- **Nuevo:** `README.md` con la descripción del portal y `CHANGELOG.md` en el repositorio.

### Notas técnicas
- En el código, `APP_VERSION` quedó como `1.5.2`; se alinea con este changelog en la próxima versión.
- La dirección se arma por partes para no escribir `//` dentro de un texto:

  ```js
  const v15Url = r => 'https:' + '/' + '/' + r;
  ```

---

## Versión 1.5.3 — Hotfix, Minor (Old)

*Apunte: registro de errores para encontrar la causa de los fallos; publicada el 3 de diciembre de 2026.*

### Por qué
- **Subió el porcentaje de errores:** en Apps Script pasó de 0.3 % a 1.05 % (últimos 7 días). Fueron 46 errores de 4.365 ejecuciones.
- **Casi todos en un solo bloque:** 36 ocurrieron el 2 de diciembre entre la 1:20 p. m. y las 4:02 p. m., en su mayoría en las consultas automáticas del chat y del estado de avisos. También fallaron un cierre de sesión y dos cargas de datos.
- **Sin mensaje de error:** esas ejecuciones duraron 0 segundos, es decir, fallaron antes de llegar a nuestro código, y la app ignoraba esos fallos sin anotarlos. No había forma de saber la causa.

### Nuevo
- **Hoja «Errores»:** cada llamada al servidor que falla queda anotada con la fecha, el usuario y su rol, la función, el mensaje de error, cuánto tardó, si la app estaba en segundo plano, si había conexión, el dispositivo y la versión de la app.
- **No se pierde nada:** si el aviso del error tampoco se puede enviar, queda guardado en el navegador (hasta 30) y se envía con la siguiente llamada que funcione.
- **Con límites:** máximo 20 errores por envío, mensajes de hasta 300 caracteres, y la hoja no pasa de 3000 filas (borra las 500 más antiguas).
- **Sin cambios para el usuario:** los mensajes de error se ven igual que antes y el registro nunca interrumpe la app.

### Notas técnicas
- `nuevo_apiLogErrores(token, items)` en `nuevo_roles.gs`: nunca lanza error; si la sesión no es válida, anota «(sin sesión)»; escribe siempre en el archivo real, también en modo prueba. La hoja se crea sola con el primer error.
- `runGAS` se envuelve en `nuevo_v15.html` para anotar cada fallo sin cambiar lo que recibe quien llama.
- `APP_VERSION` pasa a `1.5.3`. Publicada como versión 15 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 14 nuevas del registro de errores y 302 de las anteriores, todas aprobadas.

### Siguiente paso
- Con los primeros registros de la hoja «Errores» se decide la corrección, que saldría como 1.5.4.

---

## Versión 1.6 — Update & Rework, Major (Superseded)

*Apunte: clases y paquetes grupales, y una app con más vida sin quitar nada; publicada el 17 de diciembre de 2026.*

### Clases y paquetes grupales
- **Grupos:** nueva sección en Alumnos para crear, editar y eliminar grupos de 2 a 6 alumnos, con profesor, modalidad, materia, precio por hora para cada alumno y pago por hora al profesor. Solo Administración los maneja. Cada alumno muestra la etiqueta de su grupo (también en «Mis alumnos»).
- **Precio por alumno:** cada familia paga su parte y Administración pone el precio.
- **Paquete grupal:** al vender un paquete se elige «Un alumno» o «Un grupo». Para un grupo se crea un paquete igual para cada alumno activo (mismo precio y mismas horas).
- **Horas separadas:** las horas de un paquete grupal solo las usan las clases grupales, y las de un paquete individual solo las individuales.
- **Programar:** «Clase individual» o «Clase grupal». La grupal puede ir con paquete grupal o suelta (se cobra a cada alumno el mismo precio por hora). El pago al profesor viene del grupo y se puede cambiar en cada clase.
- **Pago al profesor:** una sola vez por clase, sin importar cuántos alumnos asistan.
- **Asistencia:** al reportar, el profesor marca quién asistió. Si un alumno falta, igual se le cobra y se le descuentan las horas, porque la clase se dictó. Administración puede corregir la asistencia o «perdonar la falta»: así no se cobra ni se descuenta.
- **Una clase, una tarjeta:** en el calendario, el inicio, la agenda y las planillas, la clase grupal se ve una sola vez, con ícono de grupo, nombre y número de alumnos. Las alertas tampoco se repiten por alumno.
- **Toda la clase a la vez:** editar, reportar, cancelar, reprogramar, deshacer, tiempo adicional, aprobar o rechazar y eliminar se aplican a todos los alumnos de la clase. El tiempo adicional se cobra a cada alumno presente y se le paga una vez al profesor.
- **Cruces:** se revisa al profesor y a cada alumno contra sus otras clases; si alguno choca, no se crea nada.
- **Alumnos inactivos:** no reciben clases ni paquetes nuevos del grupo. Con menos de 2 alumnos activos, la clase grupal no se puede crear.
- **Sin cambios de permisos:** los profesores siguen sin ver precios de clientes.

### Rediseño
- **Colores:** los grises salen del verde de la marca, en modo claro y oscuro (el oscuro es un poco más verdoso). Sombras teñidas, no negras, y degradados más suaves sobre las imágenes.
- **Arreglo del modo claro:** desde la 1.5, los avisos y los bloques de carga no tenían color de fondo. Ya lo tienen.
- **Pestañas:** una «píldora» se desliza hasta la pestaña elegida. En celular, la barra se desliza de lado con los bordes difuminados.
- **Carga:** los bloques grises de carga se funden con el contenido real, sin saltos.
- **Ventanas:** se abren desde el punto donde se hizo clic.
- **Buscadores:** en Alumnos y Mis alumnos, la lupa se abre como barra al usarla. En celular siempre está abierta.
- **Interruptores:** las opciones de sí o no son interruptores: «Repetir cada semana», «Ingresar el total de horas directamente», «Developer» y «Mostrar mi celular / mi correo a los demás profesores».
- **Mantener para confirmar:** en las acciones que no se pueden deshacer (eliminar, cancelar, archivar), el botón se mantiene presionado un segundo; con teclado, se mantiene Enter. Si se suelta antes, no pasa nada.
- **Botón que carga:** mientras el servidor responde, el botón muestra una barra de progreso, también al iniciar sesión.
- **Check al guardar:** un check que se llena al guardar un reporte de clase o un pago.
- **Botones:** crecen un poco al pasar el cursor (solo en computadora). Nada más se mueve ni se inclina.
- **Detalles:** botones siempre en una línea, avisos con la palabra «Urgente», «Atención» o «Listo» además del color, números alineados en tablas y montos, y un borde visible al moverse con el teclado.
- **Reducir movimiento:** si el dispositivo lo tiene activado, no hay animaciones.
- **Portal:** al compartir el enlace (por ejemplo, en WhatsApp) aparece una imagen de vista previa con el logo y la mascota.

### Notas técnicas
- **Archivos nuevos:** `nuevo_grupos.gs` (servidor de grupales) y `nuevo_v16.html` (rediseño e interfaz de grupales). También cambian `Código.gs`, `Index.html` y `nuevo_roles.gs`.
- **Hoja nueva «Grupos»** y columnas nuevas: `grupo_id` en Paquetes; `grupo_id`, `sesion_id`, `grupo_principal` y `asistencia` en Clases. Se crean solas la primera vez que se abre la 1.6.
- **Cómo se guarda una clase grupal:** una fila por alumno con el mismo `sesion_id`. Así cada alumno conserva su cobro, sus paquetes, su saldo y su historial como siempre. El pago del profesor va solo en la fila con `grupo_principal`.
- `APP_VERSION` pasa a `1.6`. Publicada como versión 16 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 86 nuevas (grupales y rediseño) y 316 de las anteriores, todas aprobadas.

<details>
<summary>Fuera de esta versión</summary>

- Clases grupales que se repiten cada semana: se programaban una por una. Llegaron en la 1.6.1.
- Botón magnético e inclinación de tarjetas: se probaron y se quitaron porque eran demasiado.

</details>

---

## Versión 1.6.1 — Update, Minor (Old)

*Apunte: clases grupales que se repiten cada semana; publicada el 17 de diciembre de 2026 y reemplazada por la 1.6.2.*

### Clases grupales semanales
- **Nuevo:** en Programar → «Clase grupal» aparece «Repetir cada semana», igual que en las clases individuales. Se eligen uno o más días por semana, cada uno con su hora, duración y modalidad.
- **¿Hasta cuándo?:** hasta una fecha, después de cierto número de sesiones o al agotar las horas del paquete grupal. En este último caso, la serie para cuando al alumno con menos horas ya no le alcanzan.
- **Vista previa:** «Ver sesiones» muestra las fechas antes de programar. Si en alguna fecha el profesor o algún alumno ya tiene clase, la marca como cruce con el nombre del alumno, y se puede saltar esa fecha.
- **Cada fecha es una clase grupal completa:** una tarjeta por clase en el calendario, con los alumnos activos del grupo, el precio por alumno y el pago al profesor una sola vez.
- **Editar o eliminar:** al cambiar o eliminar una clase grupal de una serie, se puede aplicar a «Solo esta sesión», «Esta y las siguientes» o «Toda la serie». El cambio llega a todos los alumnos de cada clase y se puede cambiar también el precio por alumno y el pago al profesor.
- **Numeración:** «sesión 2 de 8» cuenta clases, no alumnos.
- **Sin cambios:** las series individuales funcionan igual que antes.

### Notas técnicas
- `nuevo_series.gs`: la serie acepta `grupo_id`. Cada fecha crea una clase grupal (una fila por alumno activo, mismo `sesion_id`) y todas sus filas se enlazan a la serie en «Series_Clases».
- La hoja «Series» suma la columna `ID_Grupo` (se agrega sola).
- Editar o eliminar en bloque toma siempre la clase grupal completa. En una clase grupal se mantienen sus propios precios, salvo que se cambien en el formulario.
- `APP_VERSION` pasa a `1.6.1`. Publicada como versión 17 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 25 nuevas y 402 de las anteriores, todas aprobadas.

---

## Versión 1.6.2 — Hotfix, Minor (Old)

*Apunte: correcciones del análisis general de la app; publicada el 23 de diciembre de 2026.*

> [!NOTE]
> Se revisó toda la app antes de seguir con la 1.7. Los errores se encontraron en las pruebas: los datos reales se revisaron y no había pagos duplicados, saldos equivocados ni comprobantes con otro monto.

### Nuevo
- **Alumno que sale de un grupo:** si tiene clases del grupo por venir, la app pregunta si también se le quita de esas clases o si se mantiene en ellas. Al quitarlo no se le cobran; la clase sigue igual para los demás y el profesor cobra lo mismo.
- **Profesor que pasa a ser solo Administración:** se le puede pagar lo pendiente. Sigue en la planilla, con sus datos de pago, mientras tenga saldo.

### Clases grupales
- **Eliminar a un alumno:** la clase ya no pierde el pago del profesor cuando el eliminado era el primero de la lista, y el alumno deja de figurar en sus grupos.
- **Deshacer:** borra también la asistencia, así una falta perdonada antes no se queda sin cobrar después.
- **Reprogramar:** se puede mover una clase grupal a una hora cercana sin que choque consigo misma, y avisa si cualquiera de sus alumnos tiene un cruce.
- **Tiempo adicional:** la ventana muestra las tarifas del grupo. El cobro ya se calculaba bien.
- **Precio:** una clase grupal suelta ya no acepta S/ 0 al editarla.

### Series semanales
- **Editar varias sesiones:** solo cambia lo que se modificó. La hora, la duración y la modalidad se aplican a las sesiones que tenían el mismo valor; así, una serie de martes a las 4 y jueves a las 6 conserva sus dos horarios.
- **Cruces:** también se revisan entre las sesiones de la misma serie.

### Pagos y paquetes
- **Cortes de conexión:** repetir un guardado que falló ya no crea un registro duplicado.
- **Paquete que cambia de alumno:** su pago se va con él, y ninguno queda con una deuda o un saldo falso.
- **Estado del paquete:** se recalcula al cambiar su precio o su pago.
- **Constancias:** salen con el monto actual si el pago se corrigió después de registrar el comprobante.

### Sesión y permisos
- **Acceso de soporte:** el Developer ve clases, alumnos y usuarios, pero ningún monto, dato bancario, comprobante ni dirección. Esa información ya no sale del servidor.
- **«Actualizar»:** una falla temporal ya no cierra la sesión, y el aviso de «Datos actualizados» solo sale si de verdad se actualizó.
- **Cerrar sesión:** la sesión cerrada queda anulada hasta su vencimiento.
- **Modo prueba:** los contactos de prueba y los reales ya no se mezclan en el chat.

### Otros arreglos
- Un guardado reciente ya no desaparece de la pantalla por una actualización que venía en camino.
- Las clases que terminan a medianoche se reportan recién cuando acaban.
- Una clase que ya pasó a otra fecha solo se puede deshacer.
- «Historial» de datos de pago abre aunque el nombre lleve apóstrofo.
- Inicio ya no se sale de la pantalla en celulares angostos.
- El logotipo indica los formatos que de verdad acepta: PNG, JPG o WebP.

<details>
<summary>Notas técnicas</summary>

- El identificador de cada operación se da por usado solo si terminó bien, y el navegador lo repite al reintentar con los mismos datos durante 10 minutos.
- Las sesiones cerradas se guardan en las propiedades del script (`PR_REVOCADOS`), porque la memoria temporal de Google dura 6 horas como máximo y la sesión dura 12.
- El chat pasa de 3 lecturas de propiedades por consulta a 1, para no acercarse al límite diario de Google cuando haya más usuarios.
- Con la pestaña oculta, la app deja de consultar el estado de los comprobantes.
- `APP_VERSION` pasa a `1.6.2`. Publicada como versión 18 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 38 nuevas y 427 de las anteriores, todas aprobadas. Dos pruebas de series se actualizaron a la nueva regla de horarios.

</details>

---

## Versión 1.7 — Update, Major (Old)

*Apunte: reportes que no se pierden, disponibilidad de los profesores, control de sesiones y una app más rápida; publicada el 23 de diciembre de 2026.*

### Reportes
- **Borrador automático:** el reporte se guarda en el navegador mientras se escribe, también la asistencia de una clase grupal. Si se cierra la app o se corta el internet, al abrir la clase aparece lo que ya estaba escrito, con la opción de descartarlo.
- **Recordatorio para el profesor:** desde 1 hora después de terminar la clase, la app muestra un aviso con el botón «Reportar».
- **Recordatorio para Administración:** si al día siguiente sigue pendiente, el Panel de inicio y la campana indican cuántas clases faltan y de qué profesor.
- **Confirmación del tiempo adicional:** la casilla no cambió. El borrador nunca la marca: siempre lo hace la persona.

### Disponibilidad de los profesores
- **Mi disponibilidad:** pestaña nueva para los profesores.
  - **Horario semanal:** los días y las horas en que pueden dictar clases.
  - **Ocupado por un periodo:** días y horas fijos entre dos fechas. Por ejemplo, lunes y miércoles de 4 a 6 p. m. durante 6 meses. Al terminar, se libera solo.
  - **Días que no atiendo:** días completos, como feriados o exámenes.
- **Al programar:** si la clase cae fuera de su disponibilidad, la app avisa y deja continuar. Funciona en clases individuales, grupales, series y reprogramaciones. Las series marcan qué fechas quedan fuera antes de crearlas.
- **Quién la ve:** el propio profesor y Administración, que la encuentra en la ficha del «Directorio de profesores».
- Quien todavía no registra su horario no genera avisos.

### Sesiones
- **Cierre por inactividad:** 30 minutos para Administración y 2 horas para profesores. La app avisa 2 minutos antes.
- **Sesiones abiertas:** al tocar el nombre, arriba, se ve en qué dispositivos está abierta la cuenta y se pueden cerrar una por una o todas las demás.

### Velocidad

| Qué se midió | Antes | Ahora |
| --- | --- | --- |
| Peso de la página al abrir la app (comprimida) | 211 KB | 115 KB |
| Llamadas al servidor para entrar y ver los datos | 2 | 1 |
| Marcar como realizada una clase de 4 alumnos | 29 lecturas y 8 escrituras | 12 lecturas y 1 escritura |
| Programar una clase de 4 alumnos | 20 lecturas y 4 escrituras | 13 lecturas y 1 escritura |
| Eliminar una serie de 20 clases | 20 borrados | 1 borrado |
| Pedir todos los datos en segundo plano | Cada minuto | Cuando alguien guarda algo, y cada 5 minutos |

- **Guardado completo:** los cambios de una acción se guardan juntos. Si algo falla antes de guardar, no queda nada a medias.
- **Respuesta inmediata:** los cambios en «Mi disponibilidad» se ven al instante y, si no se pudieron guardar, vuelven a como estaban. Pagos, clases, permisos y eliminaciones siguen esperando al servidor.
- **Privacidad:** los datos bancarios y de dinero no se guardan en la memoria temporal compartida.

<details>
<summary>Notas técnicas</summary>

- Cada tabla se lee una vez por llamada; las escrituras se agrupan por bloques y se envían al final (`tabla_`, `volcar_`). Al tomar el bloqueo se vuelve a leer lo último guardado.
- La consulta del chat devuelve la versión de los datos (`datos_ver`); el navegador los pide solo si cambió.
- El aviso de mensajes nuevos se envía después de guardarlos, no antes.
- Los dibujos de la mascota viven en este repositorio (`/mascota`) y se descargan al mostrarse.
- El logotipo se recuerda hasta 6 horas y se renueva al cambiarlo desde la app.
- Hoja nueva: `Disponibilidad`, que se crea sola. Las sesiones se guardan en las propiedades del script, sin la clave de acceso.
- Corrección: el plan de esta versión decía que el chat leía 4 tablas aunque no hubiera mensajes. No era así; lo que se repetía sin necesidad era la carga completa de los datos cada minuto.
- `APP_VERSION` pasa a `1.7`. Publicada como versión 19 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 53 nuevas y 465 de las anteriores, todas aprobadas. La escritura agrupada se probó además en una hoja temporal de Google, que ya se envió a la papelera.

</details>

---

## Versión 1.7.1 — Hotfix, Minor (Old)

*Apunte: reportes de clases antiguas que no se guardaban; publicada el 23 de diciembre de 2026.*

- **Reportar una clase de hace más de 7 días:** «Guardar reporte» no hacía nada ni mostraba un aviso. Ahora se guarda. El error ya estaba en la 1.6.2 y se encontró probando la 1.7 con la app publicada.
- **Fecha sugerida al reprogramar:** siempre es una fecha futura del mismo día de la semana.
- **Todos los formularios:** un campo oculto ya no puede impedir que se guarde. Lo que está a la vista se sigue revisando igual.
- **Series:** en la vista previa, las fechas fuera de la disponibilidad del profesor salen en ámbar, porque son un aviso y no un error.

<details>
<summary>Notas técnicas</summary>

- La fecha para reprogramar, oculta, quedaba en el pasado, y el navegador bloqueaba el envío del formulario sin decirlo.
- `APP_VERSION` pasa a `1.7.1`. Publicada como versión 20 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 3 nuevas y 518 de las anteriores, todas aprobadas.

</details>

---

## Versión 1.7.2 — Update, Minor (Old)

*Apunte: más privacidad para los datos de los apoderados; publicada el 23 de diciembre de 2026.*

- **Datos del apoderado ocultos para el Developer:** con datos reales ya no ve el nombre ni el teléfono del responsable; en su lugar aparece «Oculto». Solo los ve en Modo prueba, donde son inventados.
- **Sin cambios para los demás:** los admins siguen viendo esos datos como antes, y los profes siguen sin verlos.

> [!NOTE]
> En esta versión los recordatorios por correo de reportes pendientes quedaron preparados pero apagados. Se activaron en la 1.8.

<details>
<summary>Notas técnicas</summary>

- El nombre y el teléfono se quitan en el servidor, así que no llegan al navegador del Developer.
- Los recordatorios están en `recordatoriosReporte()`. Para activarlos hace falta crear un activador por tiempo en Apps Script; no hay que publicar otra versión.
- `APP_VERSION` pasa a `1.7.2`. Publicada como versión 21 de Apps Script, en la misma implementación (el enlace no cambia).
- Se borraron las versiones 1 a 13 de Apps Script, que ya no se usaban.
- Pruebas: 14 nuevas y 521 de las anteriores, todas aprobadas.

</details>

---

## Versión 1.8 — Update & Rework, Major (Old)

*Apunte: calendario interactivo de disponibilidad, configuración personal y recordatorios por correo; publicada el 23 de diciembre de 2026.*

### Mi disponibilidad (rework)
- **Un solo calendario:** reemplaza los tres formularios de la 1.7. Todo se hace en la misma pestaña, y lo que cada profesor ya había registrado se conserva.
- **Dos modos con un interruptor:**
  - **No disponible:** se marcan las horas en que no se puede; todo lo demás queda disponible.
  - **Disponible:** se marcan las horas en que sí se puede; todo lo demás queda no disponible.
  - Cambiar de modo no cambia el horario real, solo qué horas se marcan.
- **Marcar:** arrastrar sobre las horas, en uno o varios días a la vez. En el celular, tocar una hora, o mantener presionado y arrastrar.
- **Cambiar:** arrastrar un bloque a otro día u hora, estirarlo desde el borde o tocarlo para editar:
  - horas exactas o todo el día;
  - cada semana (con inicio y fin opcionales) o solo por fecha, por ejemplo unas vacaciones;
  - motivo opcional;
  - todas las semanas o solo ese día.
- **Deshacer:** con el botón o con Ctrl + Z.
- **Guardado automático:** se ve al instante y se guarda en segundo plano. Sin internet no se pierde: queda en el dispositivo y se envía al volver. Si se cambió en otro dispositivo, la app pregunta con cuál quedarse.
- **Clases programadas:** aparecen encima del calendario, con un aviso si alguna cae en horas no disponibles. No se cancelan.
- **Administración** ve el mismo calendario, solo de lectura, en la ficha del «Directorio de profesores». El aviso al programar fuera de horario sigue igual.

### Configuración
- **Botón ⚙:** en la barra superior, con **Configuración**, **Novedades** (este changelog), **Ayuda y reportar un problema** y **Cerrar sesión**.
- **Todo es personal:** cada cambio afecta solo a quien lo hace, se guarda en su cuenta y lo sigue en cualquier dispositivo. El botón **↺** devuelve cada opción a su valor inicial.

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Tema | Cambia los colores de toda la app. «Automático» copia lo que eligió el usuario en su celular o computadora. | Automático, Claro, Oscuro, Programado | Automático |
| Horario del modo oscuro | Con «Programado», elige cuándo se usa el modo oscuro. | Desde y hasta | 7:00 p. m. a 6:00 a. m. |
| Tamaño de letra | Agranda o achica todo el texto de la app. | Pequeña (90 %), Normal (100 %), Grande (115 %), Muy grande (130 %) | Normal |
| Sonidos | Activa o apaga todos los sonidos de la app. | Sí, No | Sí |
| Volumen | Volumen de los sonidos. | 0 % a 100 % | 60 % |
| No molestar | Silencia sonidos y avisos emergentes en un horario. La campana los sigue guardando. | Desde y hasta | Apagado |
| Avisos por tipo | Elige qué avisos aparecen: clases nuevas, reprogramaciones, reportes pendientes, versiones nuevas. | Sí o No por cada tipo | Todos Sí |
| Vista del calendario | Cómo se abre el calendario de clases. También se cambia desde el calendario. | Día, Semana, Lista | Semana |
| Horario visible | Horas que muestran la vista Día y «Mi disponibilidad». Una clase fuera de ese horario se ve igual. | Desde 6:00 hasta 23:00 | 7:00 a 22:00 |
| Fines de semana | Muestra u oculta sábado y domingo. Si hay clases esos días, se ven siempre. | Sí, No | Sí |
| Duración al reprogramar | Duración que aparece ya elegida. Solo Administración. | La misma de la clase, 1 h, 1 h 30, 2 h | La misma de la clase |
| Modalidad al reprogramar | Modalidad que aparece ya elegida. Solo Administración. | La misma de la clase, Presencial, Virtual | La misma de la clase |
| Novedades al actualizar | Muestra un resumen del changelog la primera vez que se abre una versión nueva. | Sí, No | Sí |

> [!NOTE]
> El plan decía 1 h y Presencial al reprogramar. Se cambió a «la misma de la clase» porque una clase de 2 h o virtual habría cambiado sin querer, y con ella el cobro y el pago.

### Avisos
- **Recordatorios por correo:** si una clase sigue sin reporte 1 hora después de terminar, el profesor recibe un correo; al día siguiente, Administración recibe un resumen. Se envían entre las 7:00 a. m. y las 10:00 p. m., cada clase se avisa una sola vez y no llevan montos ni datos del apoderado.
- **Clases nuevas y cambios de fecha:** la app avisa cuando Administración programa una clase o cuando una clase cambia de fecha u hora.

### Calendario de clases
- **Tres vistas:** Día (por horas), Semana y Lista.
- **Reprogramar:** Administración puede cambiar la duración y la modalidad en el mismo paso. La app muestra qué cambia antes de guardar.

<details>
<summary>Notas técnicas</summary>

- Archivos nuevos: `nuevo_disponibilidad.gs` y `nuevo_v18.html`. La hoja `Disponibilidad` no cambia de columnas y las filas de la 1.7 se siguen leyendo.
- El horario se guarda completo con una versión (`ver`): si no coincide con la del servidor, no se pisa nada.
- Cambiar la disponibilidad ya no obliga a los demás usuarios a volver a pedir sus datos.
- Las preferencias se guardan en las propiedades del script (`PR_PREF_…`), solo lo que cambia del valor inicial.
- Los correos los envía `recordatoriosReporte()` con un activador de Apps Script cada 30 minutos.
- `APP_VERSION` pasa a `1.8`. Publicada como versión 22 de Apps Script, en la misma implementación (el enlace no cambia).
- La página pesa 137 KB comprimida (113 KB en la 1.7.2) por el calendario y la configuración.
- Pruebas: 95 nuevas y 529 de las anteriores, todas aprobadas. Incluyen miles de cambios al azar comparados con un modelo de referencia, fallas de red y dos dispositivos a la vez.

</details>

---

## Versión 1.8.1 — Hotfix, Minor, Critical (Old)

*Apunte: primeras correcciones de la auditoría de seguridad; publicada el 24 de diciembre de 2026.*

### Datos personales
- **Cerrar sesión borra todo de la pantalla:** en una computadora compartida, quien entra después ya no puede ver datos de la persona anterior.
- **Sin sorpresas al salir:** si la app estaba cargando algo cuando se cierra la sesión, esa respuesta se descarta.
- **Textos con símbolos al inicio:** lo que empieza con `=`, `+`, `-` o `@` se guarda siempre como texto y se ve igual que como se escribió.
- **Registro de errores:** solo se puede escribir con la sesión iniciada. Si algo falla antes de entrar, queda en el dispositivo y se envía al ingresar.

### Pagos
- **Aviso antes de pagar dos veces:** la app pregunta si ya hay un pago igual o si se está pagando a un profesor más de lo que se le debe en esa semana. Si es correcto, se puede registrar igual.
- **Cobros repetidos:** también pregunta si ya hay un cobro del mismo alumno, con el mismo importe y la misma fecha.
- **Sin duplicados al recargar:** si se corta la conexión, se recarga la página y se repite el mismo registro, no se guarda dos veces.
- **Importe máximo:** S/ 100 000 por registro, para detectar errores de tipeo.

### Conexión
- **Nada se queda cargando para siempre:** si el servidor no responde, la app avisa que no sabe si se guardó. Con «Comprobar» lo revisa sin duplicarlo, y el formulario no se pierde.

<details>
<summary>Notas técnicas</summary>

- El tiempo de espera es de 45 segundos; comprobantes, constancias, series y Modo prueba tienen más.
- El aviso de pagos se decide en el servidor, dentro del bloqueo de guardado, así que funciona aunque dos personas paguen a la vez.
- `APP_VERSION` pasa a `1.8.1`. Publicada como versión 23 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 39 nuevas y 624 de las anteriores, todas aprobadas.

</details>

---

## Versión 1.9 — Update & Hardening, Major (Old)

*Apunte: auditoría de seguridad de toda la app, con sus correcciones graves y altas; publicada el 24 de diciembre de 2026.*

### Contraseñas e ingreso
- **Cambiar tu contraseña:** cada persona puede hacerlo desde ⚙. Al cambiarla, se cierran sus sesiones en otros dispositivos.
- **Contraseñas temporales:** la que pone Administración a otra persona solo sirve para entrar la primera vez; la app pide elegir una propia.
- **Más difíciles de adivinar:** las nuevas llevan mínimo 10 caracteres y no pueden ser comunes, una serie ni el propio nombre. Las que ya existen siguen sirviendo.
- **Intentos fallidos:** los de un extraño ya no bloquean a la persona en un equipo donde ya entró. Si alguien prueba muchas cuentas, el ingreso desde equipos nuevos se pausa unos minutos.
- **Espacios de más:** ya no impiden entrar.

### Sesiones
- **Cerrar es cerrar:** cada sesión cerrada queda anulada, sin importar cuántas haya, y «Cerrar todas las demás» deja abierta solo la actual.
- **Modo prueba:** entrar o salir ya no alarga la sesión.

### Registro y papelera
- **Auditoría:** queda anotado quién creó, cambió o eliminó clases, pagos, paquetes, alumnos, grupos y cuentas, con el valor anterior y el nuevo. Nunca guarda contraseñas, direcciones ni cuentas bancarias.
- **Papelera:** lo que se elimina se puede restaurar desde ⚙ (solo Administración), con su fecha, quién lo hizo y el motivo.
- **Motivo:** se pide al eliminar pagos y paquetes; en las clases es opcional.
- **Pagos confirmados:** si quien lo recibió ya lo confirmó, el pago no se edita. Se elimina con un motivo y se registra otro.
- **Avisos por correo:** a la cuenta dueña de la app, cuando alguien recibe permisos de Administración o Developer.

### Respaldos
- **Copia diaria:** cada madrugada se guarda y se comprueba una copia de todos los datos. Quedan 7 diarias, 4 semanales y 6 mensuales.
- **Antes de cada versión nueva** se hace otra copia.
- **Restaurar:** se puede volver a cualquier copia; antes se guarda lo que había en ese momento.

### Datos correctos
- **Dos personas editando lo mismo:** si alguien cambió el registro mientras lo editabas, la app avisa antes de guardar encima.
- **Tarifa guardada en cada clase:** si las tarifas cambian, las clases ya programadas conservan la suya y las cuentas pasadas no se mueven.

<details>
<summary>Notas técnicas</summary>

- Archivo nuevo `nuevo_seguridad.gs`. Hojas nuevas `Auditoria` y `Papelera`; columna nueva `clave_temporal` en `Usuarios`.
- Contraseñas con PBKDF2-HMAC-SHA256 (formato v3), con las rondas ajustadas a la velocidad del servidor. Las anteriores se actualizan solas al iniciar sesión.
- El respaldo usa el mismo activador de los recordatorios, sin permisos nuevos, y copia solo los datos, sin el código.
- `APP_VERSION` pasa a `1.9`. Publicada como versión 24 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 66 nuevas y 663 de las anteriores, todas aprobadas.

</details>

---

## Versión 1.9.1 — Update & Hardening, Minor (Old)

*Apunte: segunda parte de la 1.9, con los puntos medios y leves de la auditoría; publicada el 24 de diciembre de 2026.*

### Celular y accesibilidad
- **Chat en el celular:** la lista entra completa en pantallas chicas.
- **Campos sin acercamiento:** al tocar un campo en el celular, la pantalla ya no se agranda sola.
- **Mejor lectura:** más contraste en el menú, el calendario, los importes y el modo oscuro.
- **Teclado y lector de pantalla:** todos los campos tienen etiqueta y el teclado no se sale de la ventana abierta.

### Formularios que no pierden nada
- **Límite a la vista:** cada campo tiene un máximo, con un contador al acercarse. Si pegas algo muy largo, la app avisa y no lo corta.
- **Aviso antes de cerrar:** si hay cambios sin guardar, pregunta primero.
- **Sesión vencida:** pide la contraseña ahí mismo y lo que estabas llenando sigue en pantalla.
- **Sin internet:** el mensaje explica qué pasó y qué hacer.

### Archivos y uso normal
- **Solo fotos y PDF de verdad:** se revisa el contenido del archivo, no solo el nombre, también en el logotipo.
- **Sin archivos sueltos:** al reemplazar un comprobante, la foto anterior va a la papelera de Drive.
- **Topes de uso:** 20 mensajes por minuto, 5 grupos de chat cada 6 horas (30 para Administración) y 10 cambios de perfil cada 6 horas.

### Datos personales
- **Dirección del alumno:** el profesor la ve si tiene una clase próxima o tuvo una en los últimos 30 días. Administración la ve siempre.
- **Correo confirmado:** al poner o cambiar el correo, llega un código de 6 dígitos. Los correos que ya estaban siguen sirviendo.
- **Autorización del apoderado:** se puede anotar cómo y cuándo autorizó el uso de los datos.
- **Historial de pagos del perfil:** guarda solo los últimos 4 dígitos de cada cuenta o celular.
- **Borrado a los 90 días:** se borran la dirección de un alumno eliminado, los datos de contacto y de pago de un profesor eliminado (nunca si se le debe) y las fotos de pagos eliminados. Las clases y los montos se conservan. Los datos del apoderado se agregaron en la 1.9.2.

### Velocidad con muchos datos
- **Guardar pesa menos:** con 3000 clases, cada guardado descarga unos 490 KB en vez de 3.9 MB.
- **Listas de 50 en 50:** con «Ver 50 más». El buscador de alumnos sigue buscando en todos.

### Detalles
- **Céntimos exactos** en todos los redondeos.
- **Hora de Lima** en el chat, aunque el equipo esté en otra zona.
- **Un solo intento:** tocar varias veces «Ingresar» cuenta como uno.
- **Borradores:** se guardan 2 días.

<details>
<summary>Notas técnicas</summary>

- Columnas nuevas: `eliminado_en` en `Usuarios`; `consentimiento` y `consentimiento_en` en `Alumnos`; `CorreoVerificado` en `Profes_Perfil`.
- La tipografía Figtree va dentro de la app; ya no se pide nada a Google Fonts.
- El portal lleva una política de contenido (CSP) que solo permite abrir la app de Google.
- La limpieza de datos usa el activador de los recordatorios y solo corre si ya existe la copia de ese día.
- `APP_VERSION` pasa a `1.9.1`. Publicada como versión 25 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 43 nuevas y 729 de las anteriores, todas aprobadas.

</details>

---

## Versión 1.9.2 — Hotfix, Minor (Old)

*Apunte: completa el borrado de datos de la 1.9.1; publicada el 24 de diciembre de 2026.*

- **Datos del apoderado:** su nombre y teléfono también se borran 90 días después de eliminar al alumno. Se quitan de la ficha, de la papelera y del registro de cambios.
- **Con un pago pendiente no se borran:** se conservan hasta que quede al día.
- **Alumnos eliminados antes de la 1.9:** sus 90 días empiezan a contar ahora, también para la dirección.
- **Lo que se conserva:** el nombre del alumno, sus clases y sus montos.

<details>
<summary>Notas técnicas</summary>

- Cambian `nuevo_seguridad.gs` y el número de versión en `Codigo.gs`. No hay columnas nuevas.
- Las copias de seguridad anteriores conservan esos datos hasta que se eliminan.
- `APP_VERSION` pasa a `1.9.2`. Publicada como versión 26 de Apps Script, en la misma implementación (el enlace no cambia).
- Pruebas: 11 nuevas y 772 de las anteriores, todas aprobadas.

</details>

---

## Versión 1.10 — Update & Rework, Major (Superseded)

*Apunte: interfaces distintas y personalizables, y mejora general de la página; terminada el 24 de diciembre de 2026 y publicada dentro de la 1.10.1.*

### Interfaces
- **13 interfaces para elegir:** no solo cambian los colores, también el menú, el orden de la pantalla y lo que se ve primero.

| Interfaz | Cómo es | Pensada para |
| --- | --- | --- |
| Clásica | La de siempre: pestañas arriba y la semana en columnas. | Quien ya usa la app |
| Panel | Menú a la izquierda, con la lista y el detalle a la vez. | Administración en computadora |
| Agenda | El calendario por horas ocupa la pantalla y marca la hora actual. | Quien piensa en horarios |
| Bolsillo | La próxima clase en grande, botones grandes y menú abajo. | Quien usa solo el celular |
| Paso a paso | Una pregunta a la vez, con letra grande y sin menú. | Quien se pierde con muchas opciones |
| Tablero | Columnas por estado: programada, por reportar, reportada y pagada. | Quien trabaja por pendientes |
| Cuaderno | Hojas cuadriculadas con las horas en el margen y separadores al costado. | Quien prefiere el papel |
| Pizarra | El tiempo que falta para la próxima clase y una línea de tiempo del día. | Quien trabaja de noche |
| Planilla | Todo en filas, con buscador, totales al pie y hojas abajo. | Quien prefiere las hojas de cálculo |
| Mosaico | Bloques grandes de color que sirven de menú. | Tabletas y pantallas táctiles |
| Oficina | La semana como un documento, con barra de herramientas y resumen abajo. | Quien trabaja con documentos |
| Consola | Como una biblioteca de juegos: la próxima clase destacada, una tapa por curso y los reportes como misiones. | Quien juega |
| Minimalista | Una columna, líneas finas y mucho aire; los datos extra aparecen al tocar. | Quien quiere ver solo lo necesario |

- **Variantes de cada interfaz:** todas tienen cinco.
  - **Original:** tal como se diseñó.
  - **Simple:** menos datos por clase y sin lo ya reportado.
  - **Compacta:** todo más junto, para ver más a la vez.
  - **Amplia:** letra y botones más grandes.
  - **Solo hoy:** las clases de hoy y lo que falta reportar.
- **Colores libres:** en cualquier interfaz se cambian ocho colores: principal, secundario, detalles, fondo, tarjetas, texto, líneas y clases realizadas.
  - **Cómo se eligen:** con una rueda de color, escribiendo el código hex o el RGB, o con una paleta lista.
  - **Claro y oscuro:** el fondo, las tarjetas, el texto, las líneas y las realizadas se guardan por separado en cada modo.
  - **Siempre se lee:** si una combinación no se puede leer, la app ajusta el tono lo justo y lo avisa.
- **Las mismas funciones en todas:** cada interfaz lleva todas las pestañas y opciones de la app. Solo cambia cómo se ven.
- **Alto contraste en todas:** textos con contraste mínimo de 7 a 1, bordes gruesos y sin fondos de adorno. Funciona en modo claro y oscuro.
- **Interfaz propia:** cada persona elige qué bloques ve, en qué orden y de qué tamaño, y la guarda con un nombre.
- **Vista previa:** se ve cómo queda antes de aplicarla.
- **Volver atrás:** un botón regresa a la interfaz original. Ninguna interfaz puede ocultar algo obligatorio, como un reporte pendiente.
- **En la cuenta:** se guarda igual que la configuración de la 1.8. Puede ser distinta en celular y en computadora.

### Mejora general y velocidad
- **Resumen «Mi día» como inicio del profesor:** clases de hoy, reportes pendientes y pagos, para resolverlos desde ahí. Se puede apagar en Configuración.
- **Abrir al instante:** la app muestra lo último guardado en el dispositivo y se actualiza por detrás.
- **Cargar solo lo que se usa:** se descarga únicamente la interfaz elegida, con su tipo de letra. Las demás no le pesan a nadie.
- **Revisión de todas las pantallas:**
  - en el celular, el encabezado ocupa dos filas en vez de tres y las cifras van de a dos;
  - «Clases por confirmar» se resuelve sin deslizar de lado;
  - la campana ya no se corta en pantallas chicas;
  - los textos dicen «1 clase» o «3 clases», ya no «clase(s)».
- **Peso de la página:** la primera carga pesa unos 34 KB más que en la 1.9. Al recargar se ve lo último de inmediato, sin esperar los datos.

### Cómo quedó
- **Interfaz inicial:** todos empiezan con la Clásica y cada persona elige la suya en ⚙ → «Interfaz y colores». Administración no la elige por los profesores.
- **«Mi día»:** Bolsillo, Paso a paso, Pizarra, Mosaico, Consola y Minimalista abren en su propia pantalla, porque ya resumen el día.
- **Bloques:** se ordenan en «Mi día» y en el Panel de inicio. «Por reportar», «Clases por confirmar» y «Alertas y pendientes» siempre se ven.

---

## Versión 1.10.1 — Update, Minor (Old)

*Apunte: 13 interfaces para elegir, «Mi día», y más de 25 opciones de comodidad y personalización; publicada el 24 de diciembre de 2026.*

### Lo principal
- **Incluye toda la 1.10:** 13 interfaces con colores libres, el resumen «Mi día» y la app que se abre al instante al recargar. Está en ⚙ → «Interfaz y colores».
- **Configuración más completa:** en ⚙ → «Configuración», con buscador y perfiles rápidos.

### Comodidad

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Colores por alumno | Cada profe elige un color para cada alumno en su calendario. Solo lo ve él. | Paleta de colores por alumno | Sin color |
| Horas de la semana | Muestra el total de horas de la semana junto al semáforo de carga. | Sí, No | Sí |
| Frases frecuentes | Textos personales que se insertan con un toque en las observaciones del reporte. | Crear, editar, borrar | Ninguna |
| Botones grandes | Lleva botones y casillas a 44 × 44 píxeles para tocarlos mejor en el celular. Aunque esté apagado, todo mide al menos 24 × 24 (WCAG 2.2). | Sí, No | No |
| Actualización automática | Cada cuánto la app busca cambios nuevos. Menos seguido gasta menos datos y menos ejecuciones de Apps Script. | Cada 30 segundos, 1 minuto, 5 minutos, Solo manual | Cada 1 minuto |
| Modo ligero | Apaga animaciones y mascota y carga las cosas a medida que se necesitan. Pensado para celulares lentos. | Sí, No | No |

### Personalización
- **Apariencia:** fondo (liso, puntos, cuadrícula o líneas), esquinas, espacio entre elementos, modo oscuro gris o negro puro, mascota, animaciones y confeti.
- **Texto:** tipo de letra, espacio entre líneas y formatos de fecha y hora. Los formularios usan el formato del dispositivo.
- **Menú:** pestaña al abrir, orden, ocultar pestañas, menú arriba o abajo en el celular y pestañas solo con ícono. Una pestaña oculta vuelve a verse si tiene algo pendiente.
- **Herramientas:**
  - perfiles rápidos: Estándar, Lectura cómoda, Ahorro de datos, Concentración y Compacto;
  - buscador de opciones y «Ver solo lo que cambié»;
  - exportar e importar la configuración;
  - atajos de teclado, apagados al inicio.
- **Otros:**
  - agrupar avisos por tema;
  - modo discreto: los montos se tapan hasta tocarlos;
  - zona horaria: las clases siguen en hora de Lima y se puede ver también la hora del dispositivo;
  - subrayar enlaces, ocultar textos de ayuda y confirmaciones extra.

### Opciones de developer
- **Solo para el rol Developer:** cuánto tarda cada respuesta del servidor, comparación de la versión instalada con la del changelog, recarga sin caché y acceso directo al modo prueba y al soporte.
- **Sin dinero:** no muestra nada relacionado con montos.

<details>
<summary>Notas técnicas</summary>

- Archivos nuevos: `nuevo_v110.html`, `nuevo_panel.html` y un `ifaz_…html` por cada una de las 12 interfaces nuevas.
- El panel de interfaz, la Configuración completa y los estilos de cada interfaz se descargan solo cuando se usan.
- La búsqueda de cambios pasa de cada 15 segundos a cada minuto por defecto; el chat abierto sigue cada 4 segundos.
- `APP_VERSION` pasa a `1.10.1`. Publicada como versión 27 de Apps Script, en la misma implementación (el enlace no cambia).
- **Pruebas:** 907 aprobadas (783 anteriores y 124 nuevas).

</details>

---

## Versión 1.10.2 — Hotfix & Rework, Major (Old)

*Apunte: tu diseño aparece desde el primer momento al entrar, y ahora cada diseño cambia todas las pantallas y tiene sus propias animaciones; publicada el 25 de diciembre de 2026.*

### Corrección
- **El diseño ya no llega tarde:** al entrar en un dispositivo nuevo, la app se veía unos 2 segundos en la Clásica antes de recordar el diseño elegido. Ahora el diseño llega junto con los datos y se ve desde el inicio.
- **Después de una actualización:** la app usa el diseño que ya tenía guardado y lo renueva por detrás, sin parpadeo.

### Cada diseño, en todas las pantallas
Antes el diseño solo cambiaba «Mi día», las clases y el menú. Ahora también cambia cifras, tablas, formularios, ventanas, menús, chat y avisos.

| Diseño | Cómo se ve el resto de la app | Cómo se mueve |
| --- | --- | --- |
| Panel | Cifras en una sola franja y las ventanas como un cajón al costado | El contenido sale del menú, corto y directo |
| Agenda | Todo sobre la hoja del calendario, con cifras como bloques de clase | La línea de la hora baja y descubre la página |
| Bolsillo | Tarjetas redondas, filas como fichas y ventanas que suben desde abajo | Una pantalla empuja a la otra, según hacia dónde vas |
| Paso a paso | Letra más grande, bordes gruesos y una sola columna | Un fundido tranquilo; nada se desplaza |
| Tablero | Cada bloque es una columna con su cabecera de color | Las fichas caen en su lugar, una tras otra |
| Cuaderno | Hojas cuadriculadas con margen rojo | Se pasa la hoja y se subrayan las cifras |
| Pizarra | Marcos trazados a mano y cifras grandes sin caja | Los títulos y las cifras se escriben de izquierda a derecha |
| Planilla | Celdas unidas y la celda activa bajo el cursor | Las filas se llenan al instante; nada se desliza |
| Mosaico | Las cifras son bloques de color | La pantalla crece desde el bloque que tocaste |
| Oficina | Cada pestaña es un documento y los avisos van en la barra de estado | Las hojas entran desde abajo |
| Consola | Fichas grandes con un marco que sigue al cursor | Los estantes se deslizan y los avisos se abren como un logro |
| Minimalista | Sin cajas: texto, aire y líneas finas | El texto aparece y la línea bajo el título se traza |

- **Clásica:** se queda como siempre.
- **Al cerrar una ventana:** ahora sale con el movimiento de su diseño, en vez de desaparecer de golpe.
- **Íconos:** la campana, el sol y la luna son íconos de línea, iguales en todos los dispositivos.

### Animaciones a tu gusto
- **Tres niveles:** en ⚙ → «Configuración» → «Animaciones» eliges Completas, Suaves (solo aparecer y desaparecer) o Apagadas.
- **Menos movimiento:** si tu dispositivo pide reducir el movimiento, la app usa «Suaves» sola.
- **Sin esperas:** los cambios de pestaña duran poco más de medio segundo como máximo, y una actualización automática nunca los repite.

<details>
<summary>Notas técnicas</summary>

- El ingreso avisa qué estilos ya tiene el dispositivo y el servidor agrega solo los que faltan. Si algo falla, se descargan aparte, como antes.
- Los estilos nuevos van dentro de los archivos `ifaz_…html`: cada persona descarga solo los de su diseño. La página principal pesa unos 3 KB más.
- Se corrige una descarga doble al cambiar de diseño y el color de las iniciales en alto contraste.
- La opción «Animaciones» pasa de sí o no a tres niveles; lo que ya estaba guardado sigue valiendo.
- `APP_VERSION` pasa a `1.10.2`. Publicada como versión 28 de Apps Script, en la misma implementación (el enlace no cambia).
- **Pruebas:** 938 aprobadas (907 anteriores y 31 nuevas), más la revisión de contraste de todas las pestañas en los 13 diseños.

</details>

---

## Versión 1.10.3 — Rework, Minor (Active)

*Apunte: de «Pagos» hasta la última pestaña, cada diseño acomoda, carga y anima la pantalla a su manera, también en el celular, y llega Neo-Swiss; publicada el 25 de diciembre de 2026.*

### Nuevo diseño: Neo-Swiss
Un cartel que se rearma en cada pestaña. Junta la retícula y la letra enorme del diseño suizo, sellos y kanji japoneses y cortes de afiche punk. Es el diseño número 14 y se elige aparte para computadora y para celular, en ⚙, «Interfaz y colores».

- **El cartel:** siete piezas forman un dibujo por pestaña, como un reloj en Horario, una llave en Usuarios o un recibo con su visto en Comprobantes. Al cambiar de pestaña, las piezas viajan de un dibujo al otro.
- **El título:** cambia letra por letra y muestra cuántas clases, alumnos o profesores hay.
- **La carga:** las letras del título engordan y adelgazan por turnos hasta que llegan los datos.
- **Las ventanas:** crecen desde el botón o la fila que se tocó.
- **Los kanji son adorno:** cada uno va junto a su palabra en español.
- **En el celular:** cada dibujo tiene su propia versión y «Más» abre un índice a toda pantalla.
- **Colores:** tinta, rosa pálido y bermellón, con modo claro y oscuro. Se pueden cambiar como en los demás diseños.

### Cada diseño arma la pantalla a su manera
Mis pagos, Mi perfil, Mi disponibilidad, Mis alumnos, Equipo y Chat tenían la misma estructura en todos los diseños y solo cambiaban de color. Lo mismo pasaba en Pagos, Directorio, Usuarios y Comprobantes de Administración.

| Diseño | Cómo se arma ahora | Cómo carga |
| --- | --- | --- |
| Panel | Una línea por persona o pago, y el perfil con columna lateral | Una línea avanza sobre filas quietas |
| Agenda | Pagos con la fecha al margen y alumnos por columnas de día | La línea de la hora recorre el día vacío |
| Bolsillo | Perfil como los ajustes del celular y el chat en globos | Fichas redondas que respiran por turnos |
| Paso a paso | Un pago a la vez, el perfil en pasos numerados y botones anchos | Lo dice con palabras, sin moverse |
| Tablero | Pagos en columnas por estado y cada alumno en la suya | Fichas que caen en tres columnas |
| Cuaderno | Pagos con línea de puntos y datos escritos sobre renglones | Los renglones se escriben uno por uno |
| Pizarra | Montos grandes sin caja y el chat escrito en el tablero | Trazos de tiza que se escriben y se borran |
| Planilla | Filas numeradas, con cada dato y su valor en una celda | Las celdas se van calculando |
| Mosaico | Cada persona, pago y dato es un bloque de color | Los bloques se encienden por turnos |
| Oficina | Listas numeradas, el perfil como formulario y el chat como bandeja de correo | Párrafos con el avance en la barra de estado |
| Consola | Ficha de jugador, alumnos con portada y pagos con medalla | Un marco recorre las portadas |
| Minimalista | Texto alineado en columnas, sin fotos ni recuadros | Una sola línea que crece y se va |
| Neo-Swiss | Montos y nombres enormes entre rayas, y el equipo como carteles de iniciales | Las letras del título cambian de grosor por turnos |

- **La animación se ve cuando llegan los datos:** antes se gastaba en la pantalla de carga y los datos aparecían igual en todos los diseños.
- **Una sola señal de carga:** ya no sale el círculo general encima de la carga de cada diseño.
- **Clásica:** se queda como siempre.

### En el celular
- **Listas sin mover la pantalla de lado:** Alumnos, Pagos, Directorio, Usuarios y los datos de pago de los profesores se muestran como fichas, con todos los botones a la vista. Vale para todos los diseños, menos Clásica.
- **Planilla semanal:** también se muestra como fichas, con el saldo total y «Pagar» a la vista.

### Correcciones
- **Botones fuera de la vista:** en algunas pantallas de computadora, Panel, Paso a paso y Oficina dejaban «Pagar» o «Eliminar» escondidos a la derecha de la tabla. Ahora los botones bajan de línea y, si la tabla no entra, pasa a fichas. En Clásica bajan de línea, pero en pantallas de menos de 1100 px la planilla todavía puede pedir moverse de lado.
- **Modo oscuro:** el botón principal se confundía con el fondo en Paso a paso, Tablero, Cuaderno, Planilla, Oficina y Minimalista, y el botón oscuro ahora tiene borde.
- **Enlaces de las ventanas:** llevan el color del diseño y no el azul del navegador.
- **Pizarra:** la ventana para editar horas salía transparente encima del calendario, y en un chat vacío no se leía el aviso.
- **Solo iconos:** «Más» se quedaba sin dibujo en los diseños con menú de texto.

<details>
<summary>Notas técnicas</summary>

- La composición, la carga y la llegada de cada diseño van dentro de su `ifaz_…html`: cada persona descarga solo las del suyo.
- Las tablas conservan sus filas y botones; solo cambia cómo se muestran. En computadora, Panel, Pizarra, Planilla, Oficina y Minimalista mantienen las tablas.
- El calendario de Mi disponibilidad conserva sus medidas, para que arrastrar siga igual.
- «Suaves» y «Apagadas» también valen para las cargas y la llegada de los datos.
- `APP_VERSION` pasa a `1.10.3`. Publicada como versión 29 de Apps Script, y como versión 30 con Neo-Swiss y las correcciones, en la misma implementación (el enlace no cambia).
- Archivo nuevo: `ifaz_swiss.html`. Lleva su letra dentro y solo la descarga quien elige ese diseño.
- Los estilos tienen su propia revisión (`IFZ_REV`): si cambian dentro de la misma versión, cada equipo descarga los nuevos al entrar.
- **Pruebas:** 1005 aprobadas, 36 de ellas nuevas para Neo-Swiss y las correcciones, más la revisión de contraste en pestañas y ventanas de los 14 diseños.

</details>

---

## Versión 1.10.x — Hotfix, Minor (Standby)

*Apunte: parches de emergencia sobre la 1.10.3; solo se publican si aparece un bug.*

> [!NOTE]
> No tiene contenido planeado. Si aparece un error urgente, se arregla y se publica con el siguiente número libre, sin esperar a la versión que esté en curso. Con cada versión nueva, esta sección pasa a la siguiente (por ejemplo, 1.11.x).

---

## Futuro — Update, Major (Backlog)

*Apunte: portal de clientes y chat renovado; solo si la app pasa a ser una aplicación o una web pública para clientes.*

> [!NOTE]
> Hoy el chat casi no se usa. Tiene sentido cuando existan clientes con su propio usuario.

### Portal de clientes
- **Nuevo rol Cliente:** cada cliente tiene su propio usuario.
- **Petición de clases:** el cliente envía una petición de clase desde la app.

### Chat renovado
- **Más fluido y dinámico:** que los mensajes lleguen y se vean más rápido, con una experiencia más parecida a la de las apps de mensajería que ya usan los profes.
- **Adjuntos:** enviar audios (notas de voz), fotos, videos y archivos.
- **Apodos:** cada usuario puede ponerle un apodo a sus contactos. Son personales: solo los ve quien los puso.
- **Nombres de grupos:** los chats grupales tienen nombre. Pueden cambiarlo el que creó el grupo (owner), cualquier administrador o quien el owner o un administrador autorice.
- **Mejora general:** revisar toda la función para que se use de verdad en el día a día de la agencia.
- **Optimización fuerte:** que el chat cargue y consuma menos, sin hacer más lenta el resto de la app.

### Opciones del chat
- **Envío:** Enter envía o Ctrl + Enter envía.
- **Datos:** fotos y videos automáticos o solo al tocarlos.
- **Lectura:** tamaño de los mensajes, vista previa, orden de la lista y hora en cada mensaje.
- **Notas de voz:** velocidad 1×, 1.5× o 2×.
- **Organización:** silenciar chats, fijar chats, respuestas rápidas y «Mis apodos».
- **Privacidad:** estado «en línea» y confirmación de lectura («visto»). Si se apaga el «visto», tampoco se ve el de los demás.

<details>
<summary>Por definir</summary>

- Si las peticiones de clase las aprueba Administración y qué datos pide.
- Qué ve un cliente de sus clases, pagos y profesores.
- Tamaño máximo de cada audio, foto, video y archivo.
- Dónde se guardan los adjuntos (por ejemplo, una carpeta privada de Drive) y quién puede verlos.
- Cuánto tiempo se conservan los mensajes y adjuntos.
- Qué tan «en vivo» puede ser el chat dentro de los límites de Google Apps Script.

</details>

---

<p align="center"><em>Here be dragons.</em></p>
