---
name: protokoll-ueberall
description: Sustituye los mensajes entre bots por una línea en un archivo de protocolo común que el bot principal solo lee cuando lo necesita. Usar cuando varios bots trabajen juntos, cuando un bot especializado quiera avisar de algo (inicio, avance, terminado, error, pregunta), cuando el bot principal se despierte continuamente, o cuando la parte de mensajes entre bots en el consumo sea alta.
license: MIT
compatibility: Cualquier sistema de agentes con acceso a archivos. Sin dependencias.
metadata:
  version: "1.0"
  sprache: es
---

# Protocolo común

Cada mensaje a un bot lo despierta. En cada aviso de activación lee su perfil, la lista de skills y el historial previo, aunque solo deba enterarse de una línea. Eso cuesta tiempo y consumo. Mejor: los bots especializados escriben una línea en un protocolo común. El humano solo lee el chat del bot principal, y el bot principal lee el protocolo cuando lo necesita.

## Cuándo vale este skill (si → entonces)

| Si… | entonces… |
|---|---|
| un bot especializado empieza un encargo | una línea START en el protocolo, ningún mensaje al bot principal |
| hay un avance | solo si hace falta, una línea FORTSCHRITT; evitar los avisos por etapas (25 %, 50 %, 75 %) |
| el encargo está terminado | una línea FERTIG con el resultado o una referencia al archivo; si hace falta, despertar una vez (véase la regla de activación) |
| un error o una pregunta bloquea el avance | línea FEHLER o FRAGE y despertar una vez |
| el bot principal quiere conocer el estado | leer el protocolo desde la marca de lectura, no los chats de los bots |
| el humano hace una pregunta | el bot principal responde a partir del protocolo; no se pregunta a los bots especializados |

## Formato de línea

Una línea por aviso, solo añadir, nunca modificar:

```
#<NÚM> <MARCA_DE_TIEMPO> <NOMBRE_BOT> | <TIPO> <TEXTO>
```

`<TIPO>` es uno de START, FORTSCHRITT, FERTIG, FRAGE, FEHLER (como en el volumen 2 de la guía). Ejemplo:

```
#14 2026-03-02T10:41:05+01:00 Bot-especializado-A | FERTIG El informe está como archivo informe-v2 en la carpeta <PROYECTO>
```

Los contenidos largos van en un archivo. La línea solo indica el lugar y el nombre. En el volumen 2 de la guía, los mismos datos están ordenados así: Hora | Bot | Encargo | Tipo | Estado % | Resultado. Incorpora estos campos al texto de la línea; el número correlativo ayuda a seguir leyendo de forma selectiva.

## Pasos

1. **Crear el archivo.** Con un solo bot basta un archivo `<PROTOCOLO>.log` en la carpeta de trabajo. Con varios bots, crea desde el principio un archivo por bot y un archivo de recopilación, para que la escritura simultánea no choque.
2. **Regla en los perfiles.** Anotar a cada bot especializado: «Avisa del inicio, del final, de los errores y de las preguntas con una línea en el protocolo. No escribas directamente al bot principal, salvo en caso de FRAGE o FEHLER.»
3. **Regla del bot principal.** «Lee el protocolo solo desde la marca de lectura. Recuerda el último número leído. No leas todo el historial de los bots especializados.»
4. **Regla de activación.** Una línea no despierta a nadie. Solo se despierta en los casos que hayáis acordado (por ejemplo FERTIG, FEHLER, FRAGE). Varios casos en el mismo ciclo dan un solo mensaje.
5. **Agrupar.** Un aviso «terminado, aquí está el resultado» en lugar de varios avances.
6. **Comprobar.** Después de una semana, contar: ¿cuántos avisos de activación hubo, cuántos eran necesarios? El resumen de uso de tu sistema muestra si ha bajado la parte de mensajes entre bots.

## Ejemplos

Antes: el bot especializado avisa cuatro veces por mensaje (25 %, 50 %, 75 %, terminado). El bot principal se despierta cuatro veces y cada vez lee todo su historial.
Después: tres líneas en el protocolo, un mensaje de activación con FERTIG. El consumo suele bajar, sobre todo en bots con historial largo.

Encargo a un bot especializado (modelo):

> Trabaja <ENCARGO>. Escribe al empezar una línea START y al final una línea FERTIG en el protocolo `<PROTOCOLO>.log`. Solo si algo se bloquea, una línea FRAGE y entonces avísame.

## Límites

- La escritura simultánea de varios bots en el mismo archivo puede chocar. En ese caso, llevar un archivo por bot y formar un archivo de recopilación.
- El protocolo no sustituye las preguntas de decisión al humano; esas van en el chat del bot principal.
- Los datos de acceso nunca van al protocolo.
