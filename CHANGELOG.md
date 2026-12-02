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
| [1.5.2](#versión-152--update-minor-active) | Update, Minor | Active |
| [1.6](#versión-16--update-major-in-progress) | Update, Major | In progress |
| [1.6.1](#versión-161--update-minor-planning) | Update, Minor | Planning |
| [1.6.2](#versión-162--update-minor-planning) | Update, Minor | Planning |

## Leyenda

**Estructura del título:** `Versión X.Y.Z — Categoría, Alcance, Prioridad, Apunte (Fase)`

| Parte | Qué indica | Ejemplos |
| --- | --- | --- |
| **Versión** | `X` entregas principales · `Y` mejoras del sistema · `Z` parches puntuales | `1.5.2` |
| **Categoría** | Tipo de lanzamiento | Concept, Opening, Update, Rework, Hotfix |
| **Alcance** | Magnitud del ajuste | Major, Minor |
| **Prioridad** | Urgencia, si hace falta | Critical, High, Low |
| **Apunte** | Nota complementaria (en español) | — |

### Fases

| Fase | Significado |
| --- | --- |
| **Active** | Edición desplegada en producción y operativa. |
| **In progress** | Siguiente versión inmediata: en planificación o en desarrollo. |
| **Planning** | Versión posterior ya registrada, en espera hasta que termine la anterior. |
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

## Versión 1.5.2 — Update, Minor (Active)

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

## Versión 1.6 — Update, Major (In progress)

*Apunte: clases y paquetes grupales, chat renovado, configuración personal y ajustes tras usar la 1.5.2; en planificación, todavía sin código.*

> [!NOTE]
> Esta versión se está planeando. Lo de abajo es la idea acordada hasta ahora y puede cambiar antes de empezar a programarla.

### Paquetes grupales
- **Nuevo:** paquetes para un grupo de alumnos, con el precio que pone Administración.
- **Al programar:** se puede elegir un paquete grupal para la clase.
- **Remuneración del profesor:** la define Administración, en la mayoría de los casos a mano.

### Clases grupales sueltas
- **Nuevo:** programar una clase grupal que no forma parte de ningún paquete.
- **Precio igual para todos:** Administración pone el precio por hora y se replica a cada alumno de la clase.

<details>
<summary>Por definir</summary>

- Si el precio del paquete grupal es por alumno o por todo el grupo.
- Qué pasa con el cobro y las horas del paquete si un alumno falta a una clase grupal.
- Si la remuneración del profesor es por clase o por hora, y si cambia según cuántos alumnos asisten.
- Si hay un número máximo de alumnos por clase grupal.
- Cómo se ve una clase grupal en el calendario, en «Mis alumnos» y en el reporte del profesor.

</details>

### Chat renovado
- **Más fluido y dinámico:** que los mensajes lleguen y se vean más rápido, con una experiencia más parecida a la de las apps de mensajería que ya usan los profes.
- **Adjuntos:** enviar audios (notas de voz), fotos, videos y archivos.
- **Apodos:** cada usuario puede ponerle un apodo a sus contactos. Son personales: solo los ve quien los puso.
- **Nombres de grupos:** los chats grupales tienen nombre. Pueden cambiarlo el que creó el grupo (owner), cualquier administrador o quien el owner o un administrador autorice.
- **Mejora general:** revisar toda la función para que se use de verdad en el día a día de la agencia.
- **Optimización fuerte:** que el chat cargue y consuma menos, sin hacer más lenta el resto de la app.

<details>
<summary>Por definir</summary>

- Tamaño máximo de cada audio, foto, video y archivo.
- Dónde se guardan los adjuntos (por ejemplo, una carpeta privada de Drive) y quién puede verlos.
- Cuánto tiempo se conservan los mensajes y adjuntos.
- Qué tan «en vivo» puede ser el chat dentro de los límites de Google Apps Script.

</details>

### Configuración personal
- **Botón ⚙:** en la barra superior. Abre un menú con **Configuración**, **Novedades** (el changelog), **Ayuda y reportar un problema** y **Cerrar sesión**.
- **Todo es personal:** cada cambio afecta solo a quien lo hace. No cambia nada para los demás ni da acceso a nada que su rol no permita ver.
- **Según el rol:** cada usuario ve solo las opciones de las funciones que usa. El Developer no ve opciones relacionadas con dinero.
- **Cada opción explica qué hace:**
  - nombre claro y una línea con lo que hace;
  - **Afecta a:** en qué pantallas se nota el cambio;
  - **vista previa en vivo** si la opción es visual;
  - **valor por defecto** visible y botón **↺** para restablecer solo esa opción;
  - punto **«Modificado»** si ya no está en su valor por defecto;
  - ícono **ⓘ** con una explicación más larga en las opciones menos obvias;
  - etiqueta **«Nuevo»** en las opciones que llegaron en la última versión.
- **Buscador con sinónimos:** «oscuro» encuentra *Tema*, «grande» encuentra *Tamaño de letra* y *Botones grandes*, «silencio» encuentra *No molestar*.
- **Respeta el dispositivo:** Tema y Animaciones vienen en **Automático**, que copia lo que el usuario ya eligió en su celular o computadora.
- **Se guarda solo:** sin botón de guardar; aparece un aviso breve de «Guardado».
- **Restablecer:** cada sección tiene «Restablecer esta sección» y al final está «Restablecer todo», ambos con confirmación.

<details>
<summary>Perfiles rápidos</summary>

Botones arriba de todo que cambian varias opciones a la vez. Si después se cambia una opción, el perfil pasa a llamarse «Personalizado».

| Perfil | Qué cambia |
| --- | --- |
| Estándar | Todo vuelve a su valor por defecto. |
| Lectura cómoda | Letra grande, alto contraste, animaciones reducidas y botones grandes. |
| Ahorro de datos | Fotos y videos solo al tocarlos, sin animaciones y actualización automática cada 5 minutos. |
| Concentración | No molestar activado, sin mascota, sin ayudas y solo los avisos importantes. |
| Compacto | Densidad compacta y letra pequeña, para ver más clases en pantalla. |

</details>

<details>
<summary>Apariencia</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Tema | Cambia los colores de toda la app. | Automático, Claro, Oscuro, Programado | Automático |
| Horario del tema | Con «Programado», elige cuándo se usa el modo oscuro. | Desde y hasta (por ejemplo, 7:00 p. m. a 6:00 a. m.) | 7:00 p. m. a 6:00 a. m. |
| Tipo de modo oscuro | Cambia el fondo del modo oscuro. «Negro puro» gasta menos batería en pantallas OLED. | Gris oscuro, Negro puro | Gris oscuro |
| Color de acento | Cambia el color de botones, pestañas activas y enlaces. | Verde de la marca y una paleta de colores | Verde de la marca |
| Fondo | Cambia el fondo detrás de las tarjetas. | Liso, Suave con textura | Liso |
| Esquinas | Cambia la forma de tarjetas y botones. | Redondeadas, Rectas | Redondeadas |
| Densidad | Cambia el espacio entre elementos; «Compacta» muestra más cosas en pantalla. | Cómoda, Compacta | Cómoda |
| Mascota | Define cuándo aparece la mascota. | Siempre, Solo en momentos importantes, Nunca | Solo en momentos importantes |
| Animaciones | Controla los movimientos de la interfaz. «Automático» las reduce si el dispositivo tiene activado «reducir movimiento». | Automático, Todas, Reducidas, Ninguna | Automático |
| Confeti | Muestra u oculta el confeti al confirmar pagos y logros. | Sí, No | Sí |

</details>

<details>
<summary>Texto y lectura</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Tamaño de letra | Agranda o achica todo el texto de la app. | Pequeña (90 %), Normal (100 %), Grande (115 %), Muy grande (130 %) | Normal |
| Tipo de letra | Cambia la fuente. | Estándar, Alta legibilidad | Estándar |
| Espacio entre líneas | Separa más las líneas para leer con menos esfuerzo. | Normal, Amplio | Normal |
| Formato de hora | Cómo se muestran las horas. | 12 h (3:00 p. m.), 24 h (15:00) | 12 h |
| Formato de fecha | Cómo se muestran las fechas. | 01/12/2026, 1 dic 2026, martes 1 de diciembre | 1 dic 2026 |

</details>

<details>
<summary>Accesibilidad</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Alto contraste | Aumenta el contraste de textos y bordes. | Sí, No | No |
| Botones grandes | Lleva botones y casillas a 44 × 44 píxeles para tocarlos mejor en el celular. | Sí, No | No |
| Subrayar enlaces | Subraya todos los enlaces para distinguirlos mejor. | Sí, No | No |
| Foco visible | Marca claramente dónde estás al navegar con el teclado. | Sí, No | Sí |

Aunque «Botones grandes» esté apagado, todo lo que se toca mide al menos 24 × 24 píxeles (WCAG 2.2).

</details>

<details>
<summary>Calendario y clases</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Vista al abrir | Cómo se muestra «Mis clases» al entrar. | Día, Semana, Lista | Semana |
| Horario visible | Rango de horas que muestra el calendario. | Desde 6:00 hasta 23:00, en pasos de 1 hora | 7:00 a 22:00 |
| Primer día de la semana | Día con el que empieza la semana en el calendario. | Lunes, Domingo | Lunes |
| Fines de semana | Muestra u oculta sábado y domingo. | Sí, No | Sí |
| Semáforo de carga | Muestra el color de carga semanal (verde, amarillo, rojo) en los bordes y nombres. Los límites de 4 h y 8 h no cambian. | Sí, No | Sí |
| Clases canceladas | Muestra las clases canceladas tachadas o las oculta. | Mostrar tachadas, Ocultar | Mostrar tachadas |
| Colores por modalidad | Distingue presencial y virtual con colores distintos. | Sí, No | Sí |

</details>

<details>
<summary>Chat</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Enviar con Enter | Define si Enter envía el mensaje o hace un salto de línea. | Enter envía, Ctrl + Enter envía | Enter envía |
| Fotos y videos | Define si se cargan solos o solo al tocarlos (ahorra datos). | Automático, Al tocar | Automático |
| Tamaño de los mensajes | Agranda o achica las burbujas del chat. | Normal, Grande | Normal |
| Vista previa | Muestra el inicio del último mensaje en la lista de chats. | Sí, No | Sí |
| Orden de la lista | Cómo se ordenan los chats. | Más recientes, No leídos primero | Más recientes |
| Hora en cada mensaje | Muestra la hora de envío. | Siempre, Al tocar el mensaje | Siempre |
| Velocidad de las notas de voz | Velocidad al reproducir audios. | 1×, 1.5×, 2× | 1× |
| Silenciar un chat | Apaga los avisos de un chat. Se elige desde el propio chat y se lista aquí. | 1 hora, 8 horas, Siempre | — |
| Chats fijados | Deja chats arriba de la lista. Se fijan desde el propio chat y se listan aquí. | — | — |
| Respuestas rápidas | Textos personales que se envían con un toque (por ejemplo, «Ya estoy en camino»). | Crear, editar, borrar | Ninguna |
| Mis apodos | Lista los apodos que puse, para editarlos o borrarlos. | — | — |

</details>

<details>
<summary>Avisos y sonidos</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Sonidos | Activa o apaga todos los sonidos de la app. | Sí, No | Sí |
| Volumen | Volumen de los sonidos. | 0 % a 100 % | 60 % |
| Avisos por tipo | Elige qué avisos aparecen: mensajes nuevos, clases nuevas, reprogramaciones, reportes pendientes, novedades de versión. | Sí o No por cada tipo | Todos Sí |
| Contador de no leídos | Muestra el número rojo en las pestañas con novedades. | Sí, No | Sí |
| No molestar | Silencia sonidos y avisos en un horario. | Desde y hasta (por ejemplo, 22:00 a 7:00) | Apagado |

</details>

<details>
<summary>Funciones</summary>

Interruptores para funciones opcionales. Las funciones necesarias para trabajar, como reportar clases o la casilla de confirmación del tiempo adicional, no aparecen aquí y no se pueden apagar.

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Novedades al actualizar | Muestra un resumen del changelog la primera vez que se abre una versión nueva. | Sí, No | Sí |
| Ayudas | Muestra consejos breves la primera vez que se usa una función. | Sí, No | Sí |
| Confirmaciones extra | Pide confirmar acciones comunes, como cancelar o reprogramar. Las acciones sensibles siempre piden confirmación. | Sí, No | Sí |

</details>

<details>
<summary>Rendimiento</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Actualización automática | Cada cuánto la app busca cambios nuevos. Menos seguido gasta menos datos y menos ejecuciones de Apps Script. | Cada 30 segundos, 1 minuto, 5 minutos, Solo manual | Cada 1 minuto |
| Modo ligero | Apaga animaciones y mascota y carga las cosas a medida que se necesitan. Pensado para celulares lentos. | Sí, No | No |

</details>

<details>
<summary>Detalles técnicos</summary>

- **Dónde se guarda:** en la cuenta, en una hoja «Preferencias» con una fila por usuario, para que siga igual en cualquier celular o computadora. Además queda una copia en el navegador para cargar al instante.
- **Sin parpadeo:** al abrir, se aplican primero el tema y el tamaño de letra guardados en el navegador, y luego se comparan con los del servidor.
- **Cambios en vivo:** con variables CSS, sin recargar la página.
- **Pocas llamadas:** los cambios hechos seguidos se juntan y se envían en una sola llamada.
- **Validación en el servidor:**
  - solo se aceptan opciones de una lista cerrada;
  - cada valor se ajusta a su rango;
  - las opciones de dinero se rechazan si las envía el Developer.
- **Nunca da permisos:** la configuración solo cambia cómo se ve lo que el rol ya puede ver.
- **Con versión:** la configuración guarda su propio número de versión, para que agregar opciones después no rompa lo guardado.

</details>

<details>
<summary>Por definir</summary>

- Si los admins pueden fijar valores por defecto para los usuarios nuevos, sin cambiar lo que cada uno ya eligió.
- Si los avisos pueden salir fuera de la app (correo o notificación del celular), según los límites de Google Apps Script.

</details>

### Bugfixes e improvements (por definir)
- **Por qué:** la 1.5.2 es reciente y todavía no se ha usado lo suficiente. Aquí se irán anotando los errores y las mejoras que aparezcan con el uso diario.
- **Pendiente:** sin cambios registrados por ahora.

---

## Versión 1.6.1 — Update, Minor (Planning)

*Apunte: configuración avanzada; planeada para después de la 1.6.*

> [!NOTE]
> Esta versión está en espera. Depende de la base de configuración de la 1.6 y puede cambiar antes de empezar.

### Configuración avanzada
- **Más opciones:** cada sección de Configuración suma un enlace «Más opciones» que despliega las opciones avanzadas. Quien no lo abre no ve nada distinto.

<details>
<summary>Inicio y navegación</summary>

Va aparte de la 1.6 porque toca cómo se arma la app según el rol.

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Pestaña al abrir | Pestaña que aparece primero al entrar a la app. | Cualquier pestaña disponible para el rol | Según el rol |
| Orden de pestañas | Reordena las pestañas arrastrándolas. | Orden libre | Orden actual |
| Ocultar pestañas | Esconde las pestañas que no se usan. Las necesarias para trabajar no se pueden ocultar. | Sí o No por pestaña | Ninguna oculta |
| Posición de las pestañas | En el celular, abajo se alcanzan mejor con el pulgar. | Arriba, Abajo | Arriba |
| Estilo de las pestañas | Muestra ícono y texto, o solo el ícono para ahorrar espacio. | Ícono y texto, Solo ícono | Ícono y texto |

</details>

<details>
<summary>Calendario extra</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Colores por alumno | Cada profe elige un color para cada alumno en su calendario. Solo lo ve él. | Paleta de colores por alumno | Sin color |
| Duración al reprogramar | Duración que aparece ya elegida al reprogramar una clase. | 1 h, 1.5 h, 2 h | 1 h |
| Modalidad por defecto | Modalidad que aparece ya elegida al reprogramar. | Presencial, Virtual | Presencial |
| Horas de la semana | Muestra el total de horas de la semana junto al semáforo. | Sí, No | Sí |
| Zona horaria | Para quien da clases virtuales desde otro país. Las clases se siguen guardando en hora de Lima. | Lista de zonas horarias | Lima |

</details>

<details>
<summary>Reportes de clase</summary>

La casilla de confirmación del tiempo adicional no cambia y no se puede tocar desde Configuración.

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Borrador automático | Guarda el reporte mientras se escribe; si se cierra la app, no se pierde. | Sí, No | Sí |
| Frases frecuentes | Textos personales que se insertan con un toque en las observaciones. | Crear, editar, borrar | Ninguna |
| Recordatorio de reporte | Avisa si falta reportar una clase que ya terminó. | 15, 30 o 60 minutos después, Apagado | 30 minutos |

</details>

<details>
<summary>Herramientas</summary>

| Opción | Qué hace |
| --- | --- |
| Ver solo lo que cambié | Lista solo las opciones que ya no están en su valor por defecto. |
| Exportar | Genera un código con toda la configuración personal para guardarla. |
| Importar | Pega un código exportado para recuperar la configuración. Se valida antes de aplicarse. |
| Atajos de teclado | En computadora (por ejemplo, «/» abre el buscador). Apagados por defecto. |

</details>

<details>
<summary>Avisos extra</summary>

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Resumen «Mi día» | Al abrir la app por la mañana muestra las clases de hoy y los reportes pendientes. | Sí, No | Sí |
| Agrupar avisos | Junta avisos del mismo tipo (por ejemplo, «3 mensajes nuevos»). | Sí, No | Sí |

</details>

---

## Versión 1.6.2 — Update, Minor (Planning)

*Apunte: privacidad y sesiones; planeada para después de la 1.6.1.*

> [!NOTE]
> Esta versión está en espera. Va al final porque toca el login con token y lo que ven los demás, y para entonces la base de configuración ya estará probada.

### Privacidad y sesiones

| Opción | Qué hace | Opciones | Por defecto |
| --- | --- | --- | --- |
| Modo discreto | Oculta los montos hasta tocarlos. Útil si se abre la app frente a otras personas. | Sí, No | No |
| Estado «en línea» | Muestra u oculta a los demás si estás conectado. | Visible, Oculto | Visible |
| Confirmación de lectura («visto») | Si se apaga, los demás no ven cuándo leíste sus mensajes y tú tampoco ves cuándo leen los tuyos. | Sí, No | Sí |
| Cerrar sesión por inactividad | Cierra la sesión si no se usa la app por un tiempo. | 15, 30 o 60 minutos, Nunca | Nunca |
| Sesiones abiertas | Muestra en qué dispositivos está abierta la cuenta y permite cerrar las demás. | — | — |

### Opciones de developer
- **Solo para el rol Developer:** una sección de Configuración que los demás roles no ven.
- **Contenido:**
  - cuánto tarda cada respuesta del servidor;
  - versión instalada comparada con la del changelog;
  - forzar una recarga sin caché;
  - atajo al modo prueba y al panel de soporte.
- **Sin dinero:** como en el resto de la app, nada relacionado con montos.


---

<p align="center"><em>Here be dragons.</em></p>
