---
name: langzeitprotokolle-und-gedaechtnis
description: Separa la memoria (solo reglas y hechos), el protocolo de historial de cada bot y el protocolo común, y fija cómo se lee de forma selectiva. Usar cuando un bot funcione mucho tiempo y a menudo, cuando la memoria o el perfil crezcan, cuando un bot lea muchísimo en cada llamada, o cuando el bot deba saber, tras una pausa larga, qué ocurrió antes.
license: MIT
compatibility: Cualquier sistema de agentes con acceso a archivos y función de memoria. Sin dependencias.
metadata:
  version: "1.0"
  sprache: es
---

# Protocolos a largo plazo y memoria

La memoria de un bot se lee en cada llamada. Cuanto más grande es, más cara es cada llamada, incluso la más pequeña. Por eso vale: en la memoria solo va lo que debe valer siempre. Todo lo que ocurrió va a un protocolo que se lee de forma selectiva.

## Cuándo vale este skill (si → entonces)

| Si… | entonces… |
|---|---|
| algo deba valer de forma permanente (regla, preferencia, hecho fijo) | como frase breve en la memoria |
| algo solo describa lo que ocurrió (estado, resultado intermedio, decisión con fecha) | como línea en el protocolo de historial de ese bot |
| un aviso esté destinado a otros bots o al bot principal | como línea en el protocolo común (véase el skill `protokoll-ueberall`) |
| un bot quiera saber qué ocurrió antes | buscar de forma selectiva (palabra clave, fecha) y leer desde una marca de lectura, no cargar todo |
| la memoria supere unas dos pantallas | tachar lo anticuado; pasar los detalles a archivos temáticos, la memoria sigue siendo un índice |
| el bot sea pequeño y funcione pocas veces | no introducir nada de esto; basta con una memoria breve |

## Cuándo compensa

Sobre todo con bots grandes que funcionan a menudo: muchos avisos de activación, historial largo, muchas reglas. Con un bot pequeño y poco frecuente, el mantenimiento cuesta más de lo que aporta.

## Estructura

```
<CARPETA_DE_TRABAJO>/
  protocolos/
    <NOMBRE_BOT>.log      # historial de este bot, solo añadir
    COMUN.log       # avisos entre bots
  temas/
    <TEMA>.md          # detalles que no caben en la memoria
```

Memoria (en el sistema del bot): reglas breves, una por línea. Ejemplo: «Guardar siempre los informes como archivo y comunicar solo el nombre del archivo.»

## Pasos

1. **Clasificar.** Repasar la memoria existente: lo que es regla o hecho se queda; el historial pasa al protocolo; lo anticuado se elimina.
2. **Crear los protocolos.** Un archivo por bot, más el archivo común. Formato de línea: `#<NÚM> <MARCA_DE_TIEMPO> <NOMBRE_BOT> | <TEXTO>`.
3. **Regla de escritura.** Después de cada encargo terminado, el bot escribe una línea en su protocolo: qué, cuándo, resultado, puntos abiertos. Sin transcripciones de conversaciones.
4. **Regla de lectura.** Al empezar, el bot solo lee la memoria. Los sucesos anteriores los busca con una palabra clave o lee las últimas líneas desde la marca de lectura. Nunca el archivo entero si basta una búsqueda.
5. **Ordenar.** Cada pocas semanas: mover las líneas antiguas del protocolo a un archivo histórico y comprobar si la memoria está al día.
6. **Comprobar el efecto.** Antes y después del cambio, mide el consumo del bot con el registro de mediciones (skill `messprotokoll-wochenlimit`).

## Ejemplo

Antes: la memoria contiene reglas, estados del día y motivos de decisiones. Cada aviso de activación lo carga todo.
Después: memoria con ocho reglas. El historial está en `protokolle/<NOMBRE_BOT>.log`. Ante la pregunta «¿Qué decidimos la última vez sobre <TEMA>?», el bot busca la palabra clave y lee tres líneas.

Prueba para cada línea de la memoria: ¿se beneficiaría de ella una nueva llamada dentro de medio año? Si no, va al protocolo o se borra.

## Límites

- Cuánta memoria se carga en cada llamada depende del sistema. Compruébalo en tu sistema.
- Los protocolos pueden contener información confidencial. Nunca escribir en ellos datos de acceso.
