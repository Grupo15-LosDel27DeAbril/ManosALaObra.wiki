# Entrega 3

## Casos de Uso

# ![diagrama](https://github.com/Grupo15-LosDel27DeAbril/ManosALaObra/blob/master/ManosALaObraDoc/CasosDeUso/Caso%20de%20Uso%20%20Entrega%203.png) 

## Publicar donación
- Una persona o empresa que desee donar algo (donante) completa los datos de la donación 
- El donante podrá subir una imagen guardada en su computadora o a través de una url
- La aplicación le muestra un alerta al usuario si deja algún dato sin completar y deshabilitando el botón "donar"
- El donante visualiza la nueva donación cuando vuelve al home de la aplicación.

## Solicitar donación
- Una persona que desee recibir una de las donaciones publicadas (beneficiario), se postulará haciendo clic en el botón "solicitar donación"
- La aplicación le indica al beneficiario que la solicitud se hizo correctamente
- La aplicación mostrará a la donación como pendiente.
- La aplicación deshabilitará el botón de "solicitar donación" si el usuario logueado la solicitó previamente.

## Enviar Email
- El/la solicitante de la donación (beneficiario) luego de visualizar las donaciones disponibles, elige solicita una al hacer clic en el botón "solicitar Donación".
- La aplicación le envía un email a la persona que publico la donación (donante).
- El donante asigna la donación a un beneficiario haciendo clic en "donar a".
- La aplicación le envía un email al donante para notificarlo.

## Recibir Email de Solicitud
- La aplicación le envía al donante un email indicando: donación solicitada, nombre, apellido y email del solicitante.

## Recibir Email de Donación
### flujo normal: Si resultó electo por el donante.
- La aplicación le envía un email al solicitante que ha sido beneficiario de la donación.
### flujo alternativo: No resultó electo / finalizo la donación 
- La aplicación le envía un email al solicitante que no es posible acceder a la donación solicitada.

## Asignar Donación a solicitante
- La persona que publica la donación (donante) dispone de una lista de las donaciones que va publicando ("mis donaciones").
- El donante podrá ver la lista de beneficiarios haciendo clic en "ver solicitantes".
- El donante elige entre los beneficiarios, el destinatario de la donación. 
- La aplicación actualizará el home mostrando la donación como finalizada.

## Dar por finalizada la donación
- La aplicación deshabilita la opción "solicitar donación" de la donación que el donante haya asignado a un beneficiario, impidiendo que la misma pueda seguir siendo solicitada por ningún usuario.
- el donante (quien concordando fuera de la aplicación ej: por email o por teléfono la fecha y hora de entrega) una vez realizada la entrega de la donación podrá indicar por sistema  que fue entregada haciendo clic en "marcar como entregada"
- la aplicación actualiza el estado de la donación como "entregada" y lo muestra en el home