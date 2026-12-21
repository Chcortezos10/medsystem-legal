---
layout: default
title: Política de Privacidad — app móvil MedSystem
permalink: /privacidad-app-movil/
---

# Política de Privacidad de la app móvil MedSystem (personal de salud)

> Versión [1.0] · Vigente desde [FECHA] · Publicada por **MACORP@ Soluciones Integral Empresarial** (MACORPA CIA. LTDA.,
> RUC 1793011152001). Contacto sobre la app: [CORREO DE CONTACTO DEL PROVEEDOR].

Complementa la Política de Privacidad, los Términos de Uso del personal y el aviso de privacidad del personal de la institución que usted elige, y usa sus Definiciones comunes.

## 1. Para quién es y quién trata los datos

La app es para el **personal de salud** de los establecimientos que usan MedSystem (hoy, los médicos). No es para
pacientes ni para menores de edad, y no permite crear una cuenta: la cuenta la crea la institución donde usted
trabaja.

- **Responsable del tratamiento**: la **institución** que usted elige al escanear su código QR. Ella decide para qué se
  usan los datos de sus pacientes y los de su personal, y responde por ellos.
- **Encargado del tratamiento**: MACORP@ Soluciones Integral Empresarial, que publica la app y provee la plataforma.
  Trata los datos solo por instrucción de la institución.

La app **no envía datos a MACORP@**: se conecta únicamente al servidor de la institución que usted eligió y al servicio
de inicio de sesión de esa misma institución.

## 2. Qué datos usa la app y para qué

| Dato | Para qué | Dónde queda |
|---|---|---|
| Correo y contraseña | Iniciar sesión | Se envían al servicio de inicio de sesión de la institución (Google Firebase Authentication de su proyecto). La contraseña no se guarda en el teléfono |
| Correo, si toca «¿Olvidaste tu contraseña?» | Recibir el enlace para crear una contraseña nueva | Se envía al mismo servicio de inicio de sesión de la institución, que manda el enlace a ese correo. La app no dice si el correo tiene cuenta |
| Código de verificación en dos pasos | Confirmar que es usted, si la institución o usted lo activaron | Se envía al servidor de la institución; no se guarda |
| Sesión (identificador y token) | Que no tenga que escribir la contraseña cada vez | En el almacén cifrado del teléfono (Keychain en iOS, Keystore en Android), solo en ese equipo. Se borra al cerrar sesión, y la sesión también se cierra en el servidor de la institución |
| La hora de su última actividad en la app y el tiempo sin uso de su rol | Que la sesión venza por inactividad aunque la app haya estado cerrada | En el almacén cifrado del teléfono. Se reemplaza mientras usa la app y se borra al cerrar sesión |
| La institución elegida (su nombre y la dirección de su servidor, del QR) | Saber a qué servidor conectarse | En el almacén cifrado del teléfono. Queda al cerrar sesión para no volver a escanear; «Cambiar de clínica» la borra. Su QR se vuelve a verificar cada vez que se abre la app: si venció o MedSystem lo revocó, se borra y la app pide escanear el nuevo |
| Datos de los pacientes que usted atiende (lista del día, su agenda de los próximos días con el nombre del paciente, la hora y el motivo de cada cita, consultas, antecedentes, resultados de laboratorio e imagen de lo que usted pidió, con su informe y su original) y lo que usted escribe (002, receta, órdenes, referencias, certificados, formularios, procedimientos) | Atender y registrar la consulta, igual que en la web de la institución | En el servidor de la institución. La app los muestra mientras los usa y no los guarda en el teléfono, salvo lo de la fila siguiente |
| Lo que usted escribe en el 002 y la receta y todavía no llegó al servidor (sin conexión, o la app se cerró antes de guardar) | Que no se pierda: al volver a abrir esa consulta, la app le ofrece recuperarlo | En el almacén cifrado del teléfono, solo en ese equipo y solo para usted (otro usuario del mismo teléfono no lo ve). Se borra en cuanto llega al servidor, si usted lo descarta, al firmar y al cerrar sesión. Pasadas 12 horas ya no se ofrece y se borra al volver a abrir esa consulta. Si la sesión vence por inactividad se conserva, para ofrecérselo al volver |
| Si la app falla al mostrar una pantalla: qué falló (el tipo y el mensaje del error y en qué parte del código de la app), en qué sección de la app, la versión de la app y del sistema del teléfono, la hora y su usuario | Que la institución y el proveedor de la app se enteren de la falla y la corrijan | Se envía **solo al servidor de la institución**, que lo guarda 90 días. Antes de enviarlo, la app quita del mensaje los números largos (cédulas, teléfonos), los correos, los identificadores y lo que va entre comillas, y nunca agrega a propósito datos de un paciente. Sin conexión o sin sesión espera en el almacén cifrado del teléfono (a lo sumo 20 avisos) hasta poder enviarse; cerrar sesión lo borra. La pantalla de error no le muestra el mensaje |
| Cada 1 minuto con la app abierta, y al volver a ella: si hay resultados nuevos de lo que usted pidió | Avisarle en el menú y en la consulta, con los valores críticos primero | La pregunta va solo al servidor de la institución; con la app en segundo plano no pregunta. Al abrir un resultado, el servidor lo marca como visto. La imagen de un estudio (placa, ecografía) se muestra desde la memoria de la app y no se guarda en el teléfono |
| Al tocar «Ver imágenes» de un estudio de imagen: el enlace del visor de imágenes de la institución | Ver el estudio completo en el visor que la institución contrató | Se abre en el navegador del teléfono, fuera de la app; el servidor de la institución registra que usted lo abrió. Lo que pasa en el visor lo rige la institución y ese proveedor |
| El PDF de una atención o de un resultado que usted imprime o comparte | Imprimirlo o guardarlo donde usted elija | Mientras se imprime o comparte, en una carpeta temporal privada de la app. Se borra antes del documento siguiente, al abrir la app y al cerrar sesión. Adónde va después lo decide usted en el menú de imprimir o compartir del teléfono |

## 3. Permisos del teléfono

La app pide cada permiso solo cuando lo necesita, y usted puede negarlo o quitarlo en los ajustes del teléfono.

- **Cámara**: solo para leer el código QR de la institución. No toma fotos ni las guarda.
- **Micrófono y reconocimiento de voz**: solo cuando usted toca el botón de dictar en un campo. La voz se reconoce
  **en el teléfono** y no sale de él; si el teléfono no puede reconocerla sin enviarla afuera, la app no dicta. Lo que
  se envía al servidor de la institución es el **texto**, como si usted lo hubiera escrito.
- **Huella, rostro o código del teléfono**: para retomar la sesión. La verificación la hace el sistema del teléfono; la
  app solo recibe si fue correcta o no. Nunca recibe ni guarda sus datos biométricos.

## 4. Lo que la app no hace

- No tiene publicidad ni la usa.
- No usa herramientas de analítica, de seguimiento ni de reporte de errores de terceros: si la app falla, el aviso va
  solo al servidor de la institución (sección 2).
- No vende ni comparte datos con fines comerciales.
- No accede a sus contactos, fotos, ubicación ni a otras apps.
- No permite que el respaldo del teléfono copie lo guardado por la app a otro equipo.

## 5. Con quién se comparten los datos

- Con la **institución** que usted eligió (su servidor), que es la responsable.
- Con **Google Firebase Authentication**, el servicio de inicio de sesión del proyecto de esa institución: correo,
  contraseña y sesión.
- Con lo que usted elija al **imprimir o compartir** un documento (una impresora, una app de archivos).

Los proveedores de infraestructura de la institución están en la sección 1.4 de la Política de Privacidad.

## 6. Seguridad

- Toda la comunicación va cifrada (https) y solo al servidor de la institución elegida; el código QR va firmado por
  MedSystem, así que la app no se conecta a un servidor que se haga pasar por una institución. El QR tiene fecha de
  vencimiento y MedSystem puede revocarlo; la app lo vuelve a verificar cada vez que se abre.
- Con la sesión abierta, el teléfono no deja sacar capturas ni grabar la pantalla de la app, y la app no muestra su
  contenido en la lista de apps recientes.
- La sesión se cierra sola después del tiempo sin uso que fija la institución para su rol (60 minutos si no fijó otro),
  también si ese tiempo pasó con la app cerrada.
- Al volver a la app después de un rato, se pide la huella, el rostro o el código del teléfono, si el teléfono los tiene;
  hasta entonces lo que estaba abierto queda tapado.
- Antes de pedir la contraseña la app muestra el nombre de la institución tal como lo firmó MedSystem y la dirección de
  su servidor.
- Lo que se escribe en la app no se ofrece al autorrelleno del teléfono (gestores de contraseñas, el llavero), salvo el
  correo y la contraseña de entrar. Las sugerencias del teclado las controla el teclado que usted instaló: si no quiere
  que aprenda de lo que escribe, use su modo de incógnito o apague las sugerencias personalizadas.
- Los avisos de fallas de la app no llevan números de cédula o teléfono, correos, nombres ni textos escritos: se
  quitan en el teléfono antes de enviarse.
- **Cerrar sesión** borra del teléfono todo lo que la app guardó (también el último PDF impreso o compartido), menos la
  institución elegida, y cierra la sesión también en el servidor de la institución.
- **Desinstalar** la app borra lo que guardó. En el iPhone, el sistema conserva el almacén cifrado después de
  desinstalar: por eso, al abrir la app instalada de nuevo, lo primero que hace es borrar todo lo que quedó de la
  instalación anterior (la sesión, la institución y lo escrito sin enviar).

## 7. Cuánto tiempo se conservan

En el teléfono, la sesión dura hasta que usted cierra sesión, vence por inactividad o desinstala la app. Lo escrito que
no llegó al servidor se ofrece durante 12 horas y se borra como dice la sección 2; al entrar, la app borra lo que haya
quedado vencido o de otra persona que usó el mismo teléfono. Los avisos de fallas de la app los
conserva la institución 90 días y después se borran. Lo que usted
registra en la historia clínica lo conserva la institución el tiempo que exige la normativa, como se indica en la
Política de Privacidad (sección 1.6) y en el aviso de privacidad del personal.

## 8. Sus derechos y cómo eliminar la cuenta

Sus derechos de acceso, rectificación, eliminación, oposición y portabilidad se ejercen ante la **institución**, que es
la responsable: escriba a su Delegado de Protección de Datos. La cuenta la crea y la da de baja la institución; para
eliminarla, pídaselo a ella. Los documentos clínicos que usted firmó no se eliminan, porque la ley obliga a conservar la
historia clínica. Para borrar del teléfono lo que guardó la app, cierre sesión o desinstálela.

Para preguntas sobre la app misma: [CORREO DE CONTACTO DEL PROVEEDOR].

## 9. Cambios a esta política

Cada cambio se publica en esta misma dirección con un nuevo número de versión y fecha. Si una versión de la app empieza
a usar un dato o un permiso nuevo, esta política se actualiza **antes** de publicar esa versión.
