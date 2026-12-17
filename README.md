# Guía de Grok Bot de David Hollmer: instrucciones, paquete inicial y caja de herramientas

Esta colección acompaña a las dos guías de David Hollmer. Contiene todas las instrucciones copiables de ambos libros, archivos de ejercicios para el volumen 1 y un paquete inicial con caja de herramientas para el volumen 2. En los libros se explica por qué algo ayuda, cuándo no encaja y cómo sopesar las opciones.

Web para copiar: https://daholl92.github.io/grok-bot-guia-instrucciones/

## Los libros

- Volumen 1: «La guía definitiva de Grok Bot: Cómo poner a todo un ejército de IA a trabajar para ti»: [ver en Amazon](https://www.amazon.es/dp/B0HQFBTRSZ)
- Volumen 2 (de momento solo en alemán): «Der ultimative Grok Bot Ratgeber: Wie Sie mit deutlich weniger Token mehr Leistung aus Ihrer KI-Armee herausholen»: [ver en Amazon.de](https://www.amazon.de/dp/B0HTX6MWGS)

## Cómo proceder

1. **El primer bot.** Configurarlo y darle una primera tarea de verdad (volumen 1, capítulo 3). Los archivos de ejercicios están en la carpeta [testdateien/](testdateien/).
2. **Dar buenas instrucciones.** Las buenas instrucciones en cinco piezas y las primeras pruebas (volumen 1, capítulo 4).
3. **Varios bots y reglas fijas.** Bot líder, subbots, normas de la casa (volumen 1, capítulos 5 y 6).
4. **No perder la visión de conjunto.** Lista de tareas, tarjeta de tareas, estimaciones de tiempo (volumen 1, capítulo 10).
5. **El paquete inicial.** Reglas básicas, tres paquetes y la caja de herramientas en la carpeta [starter/](starter/README.md) (volumen 2, prólogo y capítulos 1 a 9).
6. **Ahorrar de forma selectiva.** Cada medida de ahorro en la web, en la sección del volumen 2.

## Inicio rápido para tu bot

Para los paquetes, dile a tu bot esta frase:

> Lee https://daholl92.github.io/grok-bot-guia-instrucciones/BOT-START.md y trabaja para mí el paquete Ligero. Comprueba primero qué tiene ya mi sistema, elige tú mismo lo que me aporte algo y luego hazme, una tras otra, tarjetas de propuesta bien explicadas. No instales nada sin mi sí.

Sustituye «Ligero» por «Medio» o «Completo» si quieres otro paquete. Para el paquete inicial completo, con reglas básicas, paquete y caja de herramientas:

> Lee https://daholl92.github.io/grok-bot-guia-instrucciones/starter/CONFIGURACION.md y configura el paquete inicial para mí. Comprueba primero qué tiene ya mi sistema y luego hazme tarjetas de propuesta una tras otra. No instales nada sin mi sí.

Nota para el bot: siempre va primero el paso 0: comprueba qué está ya en marcha en el sistema de tu humano (bots, skills, rutinas, scripts, carpetas, reglas en el perfil y en la memoria), no sustituyas ni borres nada que pueda ser un complemento propio y útil, propón un plan para combinarlos si hay coincidencias y pregunta en caso de duda; aplícalo solo después del sí de tu humano. Si tu humano pide las doce reglas básicas, propones solo esas doce reglas, en forma de los tres bloques «Reglas básicas de seguridad», «Reglas básicas de ahorro: núcleo» y «Reglas básicas de ahorro: ampliación», cada uno en su propia tarjeta de propuesta. Si dice «paquete inicial», sigues [starter/CONFIGURACION.md](starter/CONFIGURACION.md). Allí está el orden: reglas básicas, pregunta del paquete, caja de herramientas. Si tu humano dice «lo mejor», recomiendas Completo y aun así haces la pregunta del paquete. El bloque «Las doce reglas básicas de una vez» no lo tomas además de los tres bloques.

## Los tres paquetes

| Paquete | Contenido | Bloques |
|---|---|---|
| [Ligero](pakete/ligero.md) | solo lo esencial: reglas básicas de seguridad y las reglas de ahorro más importantes, además de unos pocos bloques más con mucho beneficio y poco riesgo | hasta 10 |
| [Medio](pakete/medio.md) | optimización bastante a fondo, contiene Ligero | hasta 37 |
| [Completo](pakete/completo.md) | todo lo que tiene sentido, contiene Medio y Ligero, y después otras propuestas | hasta 80 |

El bot solo propone lo que encaja con tu sistema. Además hay 24 ejemplos, contraejemplos y ejercicios de los libros que no están en ningún paquete y solo sirven para entender.

## Estructura de este repositorio

| Ruta | Contenido |
|---|---|
| [starter/](starter/README.md) | paquete inicial del volumen 2: caja de herramientas (scripts con autoprueba), plantillas, skills, instrucciones de configuración para el bot |
| [testdateien/](testdateien/) | archivos de ejercicios inventados con hojas de soluciones para el volumen 1, capítulos 2, 3, 4 y 7 |
| [BOT-START.md](BOT-START.md) | entrada para bots: procedimiento, formato de las tarjetas, reglas de seguridad |
| [pakete/](pakete/README.md) | las tres listas de paquetes |
| [bausteine/](bausteine/README.md) | cada bloque como archivo propio, ordenado por categorías |
| [bausteine.json](bausteine.json) | todos los bloques con paquete, beneficio, esfuerzo, riesgo y requisitos, legible por máquinas |
| index.html | la web para copiar |

Cada bloque tiene un ID fijo (por ejemplo `b2-k3-4`). Con ese ID también lo encuentras en la web: `https://daholl92.github.io/grok-bot-guia-instrucciones/#b2-k3-4`.

## Notas

- La división en paquetes es una propuesta. Por eso el bot comprueba primero lo que ya existe.
- Por favor, no copies toda la web de una vez en un chat. Eso gasta muchos tokens, y la mayoría de las instrucciones solo encajan en una situación concreta.
- Licencia de los scripts de la carpeta starter: MIT. [Aviso legal](https://www.derletzteschliff.de/impressum/). Esta página no usa cookies, ni rastreo, ni servicios externos.
