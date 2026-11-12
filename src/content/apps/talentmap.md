---
title: "Talent Map"
shortDescription: "Disponibilidad de aulas en tiempo real, mapa del campus y coordinación de traslados por código QR para la comunidad académica de FIME Coquimatlán."
category: "Educación y Operación Académica"
lastUpdated: "12 de noviembre de 2026"
platforms: ["Android", "Web"]
developer: "ICI Laboratories (Club educativo)"
contactEmail: "icilaboratories@gmail.com"
order: 6
icon: "talentmap"
summary:
  whatIs: "Talent Map es una aplicación móvil y servicio web para consultar la disponibilidad de aulas y laboratorios y registrar traslados de grupo mediante códigos QR en el campus FIME Coquimatlán."
  dataUsed: "Identificador del grupo académico vinculado, rol operativo (jefe de grupo o suplente), token de sesión del dispositivo y eventos de traslado o liberación de aula."
  purposes: "Mostrar en tiempo real qué aulas están disponibles o en uso y permitir que representantes de grupo autorizados registren traslados y salidas de salón."
  contact: "icilaboratories@gmail.com"
accountDeletion:
  supported: true
  email: "icilaboratories@gmail.com"
  subject: "Solicitud de baja o desvinculación — Talent Map"
offlineOnly: false
---

**Talent Map** es desarrollada por **ICI Laboratories**, un club educativo independiente impulsado por estudiantes.

Talent Map facilita la consulta de disponibilidad de aulas y laboratorios y la coordinación de traslados académicos de grupo mediante códigos QR físicos colocados en los espacios del campus.

---

## 01. Modalidades de uso y datos tratados

Talent Map opera bajo dos modalidades claramente diferenciadas:

### Consulta pública del mapa y catálogo de aulas
- **Sin inicio de sesión ni registro:** Cualquier estudiante o docente puede abrir la aplicación y consultar el mapa del campus, el estado operativo de las aulas (*Liberada*, *En horario*, *En uso* o *Cerrada*) y el horario de referencia sin crear una cuenta ni proporcionar datos personales.
- **Caché local de respaldo:** La aplicación guarda localmente en el dispositivo la última instantánea recibida del catálogo de aulas para permitir su consulta cuando la conexión es intermitente.

### Vinculación opcional de representantes de grupo
- **Clave temporal de coordinación:** Los jefes de grupo o suplentes autorizados pueden vincular su dispositivo ingresando un código temporal de un solo uso generado desde la consola de coordinación académica.
- **Datos almacenados al vincular un dispositivo:**
  - Identificador del grupo académico (por ejemplo, `4D`) y rol asignado (`jefe` o `suplente`).
  - Token criptográfico de sesión almacenado localmente en el dispositivo y su resumen (*hash*) en el servidor de Talent Map para autenticar las operaciones del grupo.
  - Fecha y hora de vinculación y de última actividad operativa.
- **Registros de actividad de aulas:** Cuando un representante vinculado registra un traslado hacia un aula disponible o libera su salón actual, el servidor conserva una bitácora operativa con el identificador del grupo, el rol que ejecutó la acción, el aula de origen, el aula de destino y la marca de tiempo.

---

## 02. Permisos del dispositivo

Para habilitar sus funciones operativas, la aplicación móvil solicita únicamente los siguientes permisos:

### Cámara (`android.permission.CAMERA`)
- **Finalidad exclusiva:** Escanear en tiempo real los códigos QR identificadores colocados en la entrada de las aulas y laboratorios (formato `talentmap://space/fime/<id>`).
- **Procesamiento efímero en el dispositivo:** Los fotogramas de la cámara se analizan localmente en memoria para detectar el código QR. Talent Map **no toma fotografías, no graba video, no almacena imágenes en el dispositivo ni transmite contenido visual a ningún servidor**.
- **Alternativa manual:** Todas las funciones de consulta y traslado pueden utilizarse seleccionando el aula directamente desde el mapa o la lista sin conceder el permiso de cámara.

### Acceso a red (`android.permission.INTERNET`)
- **Finalidad:** Consultar el estado actualizado del catálogo de aulas y enviar las solicitudes de vinculación, traslado o liberación de salón al servidor de Talent Map (`https://talentmap.ici-labs.com`).

---

## 03. Finalidades del tratamiento y uso sin publicidad

La información tratada en Talent Map se utiliza exclusivamente para:

1. Presentar a la comunidad estudiantil y docente el estado actualizado de ocupación y liberación de aulas y laboratorios.
2. Verificar que las solicitudes de traslado y liberación de salón provengan de un representante de grupo con sesión activa.
3. Permitir a la coordinación académica administrar los grupos activos, consultar la bitácora operativa de salones y revocar sesiones en caso de cambio de representante o extravío de dispositivo.

Talent Map **no incluye anuncios comerciales, SDKs de rastreo publicitario, venta de datos a terceros ni perfilamiento de comportamiento**. No solicita ni recopila ubicación GPS en segundo plano, libreta de contactos, micrófono ni archivos personales del teléfono.

---

## 04. Desvinculación y eliminación de datos {#eliminacion-de-cuenta}

Puedes desvincular tu dispositivo o solicitar la baja de tus registros de coordinación en cualquier momento:

- **Desde la aplicación móvil:** En la pestaña **Mi grupo**, selecciona la opción **Desvincular en este teléfono** para borrar de inmediato el token de sesión almacenado localmente.
- **Desde la consola de coordinación:** El personal de coordinación puede revocar de forma inmediata cualquier sesión activa o emitir un nuevo código de reemplazo, lo que invalida automáticamente el acceso anterior.
- **Por correo electrónico:** Puedes solicitar la revocación de sesiones o la eliminación de registros asociados escribiendo a [icilaboratories@gmail.com](mailto:icilaboratories@gmail.com) o siguiendo el [procedimiento de solicitudes de privacidad](/solicitudes/).

---

## 05. Seguridad y conservación

Las comunicaciones entre la aplicación móvil y el servidor de Talent Map se realizan mediante conexiones cifradas (`HTTPS / TLS`). Los códigos de vinculación tienen una vigencia temporal limitada de 15 minutos y se invalidan tras su primer canje. Los tokens de sesión se almacenan en el servidor mediante funciones resumen (*SHA-256*) y pueden revocarse en cualquier momento.

---

## 06. Contacto

**Responsable del tratamiento:** Pedro Antonio Ibarra Facio, operador del club educativo independiente ICI Laboratories. Consulta el [procedimiento de solicitudes de privacidad](/solicitudes/) para el contacto común y el ejercicio de derechos.

Para consultas técnicas, operativas o de privacidad sobre Talent Map:

- **Contacto y Privacidad:** [icilaboratories@gmail.com](mailto:icilaboratories@gmail.com)
- **Servicio Web:** [https://talentmap.ici-labs.com](https://talentmap.ici-labs.com)
- **Centro de Privacidad:** [https://privacy.ici-labs.com](https://privacy.ici-labs.com)
