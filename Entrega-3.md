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
- El beneficiario deberá completar los datos pedidos por el sistema en el formulario y finalizara la carga haciendo clic en el botón "enviar".
- La aplicación mostrará a la donación como en curso y actualizará la cantidad de personas que solicitaron la misma.

## Enviar Email
- El/la solicitante de la donación (beneficiario) luego de visualizar las donaciones disponibles, elige solicita una al hacer clic en el botón "solicitar Donación".
- La aplicación le envía un email a la persona que publico la donación (donante) y al beneficiario.
- El donante asigna la donación a un beneficiario haciendo clic en "donar a".
- La aplicación le envia un email al donante para notificarlo.

## Recibir Email de Solicitud
- La aplicación le envía al donante un email indicando: donación solicitada, nombre, apellido y email del solicitante.

## Recibir Email de Donación
- La aplicación le envía al solicitante un email indicando que donación solicito y que la solicitud se realizo correctamente.
### flujo normal: Si resultó electo por el donante.
- La aplicación le envía un email al solicitante que ha sido beneficiario de la donación.
### flujo alternativo: No resultó electo / Se dio de baja la donación
- La aplicación le envía un email al solicitante que no es posible acceder a la donación solicitada.

## Dar de Baja la Donación
- La persona que publica la donación (donante) podrá dar de baja por distintos motivos (porque lo donó, por fecha de expiracion, otro motivo) la donación publicada haciendo clic en "eliminar donación".
- La aplicación actualizara el home dejando de mostrar la donación dada de baja.