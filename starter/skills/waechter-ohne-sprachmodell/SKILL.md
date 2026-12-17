---
name: waechter-ohne-sprachmodell
description: Configura un vigilante que, como script sin modelo de lenguaje y sin consumo, comprueba si ha pasado algo y solo despierta al bot cuando hay un motivo (con plazo de bloqueo y señal de vida). Usar cuando una rutina solo deba mirar si ha pasado algo, cuando las rutinas generen mucho consumo, cuando haya que detectar bloqueos o plazos próximos, o cuando un bot se despierte cada minuto.
license: MIT
compatibility: Cualquier sistema con scripts (p. ej., Python 3 o shell) y una forma de despertar a un bot (aviso de activación/webhook o evento). Sin dependencias fijas.
metadata:
  version: "1.0"
  sprache: es
---

# Vigilante sin modelo de lenguaje

Separa la pregunta «¿Ha pasado algo?» de la pregunta «¿Qué significa eso?». La primera la responde un script sin consumo. Solo la segunda necesita un modelo de lenguaje y puede costar consumo.

## Cuándo vale este skill (si → entonces)

| Si… | entonces… |
|---|---|
| una rutina solo mira y casi nunca encuentra nada | sustituirla por un script que solo despierta al bot si encuentra algo |
| un bot deba reaccionar enseguida a un suceso | usar el evento en lugar de la comprobación continua, si el sistema lo ofrece |
| varios motivos venzan a la vez | un mensaje con todos los motivos, no varios |
| el mismo motivo persista | volver a despertar solo después del plazo de bloqueo |
| una vigilancia se pause a propósito | documentarlo: mientras esté en pausa, nadie avisa |
| un encargo espere o esté detenido a propósito | no contarlo como bloqueo |
| el propio vigilante pueda fallar | escribir una señal de vida y comprobarla de vez en cuando |

## Qué comprueba el vigilante (ejemplos)

- ¿Se envió un resumen de estado en el ritmo acordado?
- ¿Lleva un encargo en curso demasiado tiempo sin dar señales de vida (bloqueo)? Los encargos en espera y los detenidos no cuentan.
- ¿Hay líneas nuevas en el protocolo (desde la marca de lectura)?
- ¿Se acerca una cita o un plazo sin que conste como hecho?

El vigilante solo reconoce el avance en líneas de protocolo expresas (p. ej., FORTSCHRITT o FERTIG con el nombre del encargo), no en cualquier porcentaje del texto.

## Pasos

1. **Lista de rutinas**: crearla y anotar con qué frecuencia funciona cada una a la semana. Cada una que funcione a menudo y encuentre algo pocas veces es candidata.
2. **Elegir el ciclo de comprobación.** Cinco minutos o menos a menudo suele bastar; los ritmos dependen de la necesidad, no de la técnica.
3. **Hacer que se escriba el script.** Encargo al bot (modelo más abajo). El script no debe llamar a ningún modelo de lenguaje.
4. **Incorporar reglas de activación:**
   - un aviso de activación por ciclo de comprobación,
   - un plazo de bloqueo por motivo (propuesta: la misma duración que el ritmo del resumen de estado),
   - aviso de activación solo con un motivo breve en el texto.
5. **Señal de vida.** El script escribe una línea por pasada («tarjeta en orden, un encargo activo»). Si no aparece, el propio vigilante tiene un problema.
6. **Periodo de prueba.** Observar varias ejecuciones y reunir las falsas alarmas; solo después confiar. Las primeras semanas son de rodaje.
7. **Leer el protocolo.** Si un motivo se avisa cien veces y nadie actúa, el ajuste no es correcto.

## Encargo para el bot (modelo)

> Escribe un pequeño script de Python `<VIGILANTE>.py` sin modelo de lenguaje. Comprueba cada <N> minutos: (1) <COMPROBACIÓN A>, (2) <COMPROBACIÓN B>. Escribe en cada pasada una línea en el protocolo `<PROTOCOLO>.log`. Si hay un motivo, lanza una vez el aviso de activación (dirección y clave desde variables de entorno), con un plazo de bloqueo de <M> minutos por motivo. Pruébalo con al menos cinco casos (ningún motivo, un motivo, dos motivos, motivo persistente, encargo detenido) y muéstrame la salida de la prueba.

## Reglas para los datos de acceso

La dirección del aviso de activación y su clave son como la llave de casa. Nunca van en un chat, un documento ni en esta plantilla. Solo en una variable de entorno o en un archivo protegido.

## Lecciones del uso diario

- El vigilante necesita mantenimiento como cualquier herramienta. Falsas alarmas típicas: encargos detenidos a propósito o solo en espera, grandes acciones de copia que de pronto muestran muchos archivos nuevos.
- Una rutina en pausa ya no comprueba nada, y sus alarmas también quedan mudas. Eso vale para el vigilante y para cada rutina por separado.
- Un script que despierta a un bot también es una rutina y va en tu lista de rutinas.

## Ejemplo

Una asociación quiere un recordatorio de su próximo evento. El script comprueba la fecha una vez al día. Tres semanas, una semana y un día antes, despierta al bot con el motivo. Los demás días no hay consumo.

## Límites

Un vigilante no sustituye el control del consumo. Dice que algo ocurrió, no si es importante.
