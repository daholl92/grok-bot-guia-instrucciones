# Paquete inicial: herramientas y plantillas para un sistema de bots ahorrador

Esta carpeta contiene todo lo que puedes descargar para configurar un sistema de bots ahorrador: pequeños scripts sin modelo de lenguaje, plantillas y skills. Los scripts hacen aquello para lo que no hace falta un modelo de lenguaje: contar, comparar, buscar, mirar si ha pasado algo. Así tus bots solo leen lo que de verdad requiere criterio, y eso ahorra tokens.

Por qué es así y cómo encajan las piezas se explica en el libro. Aquí solo encontrarás lo imprescindible para la configuración.

- Volumen 1: «La guía definitiva de Grok Bot: Cómo poner a todo un ejército de IA a trabajar para ti» ([en Amazon](https://www.amazon.es/dp/B0HQFBTRSZ))
- Volumen 2 (de momento solo en alemán): «Der ultimative Grok Bot Ratgeber: Wie Sie mit deutlich weniger Token mehr Leistung aus Ihrer KI-Armee herausholen» ([tapa blanda en Amazon.de](https://www.amazon.de/dp/B0HTX6MWGS))

¿Tu bot ya tiene algo en marcha, por ejemplo una tarjeta, un protocolo o un vigilante? Entonces el bot no sustituye nada ni introduce nada por duplicado, sino que te avisa, te muestra lo que ha encontrado y propone un plan para combinar ambas cosas. Solo lo aplica después de tu sí. Esto se explica en el apartado «Si ya tienes algo en marcha» de [CONFIGURACION.md](CONFIGURACION.md).

## Cómo configurar el paquete inicial

No tienes que programar nada tú. Copia esta frase en el chat de tu bot principal:

> Lee https://daholl92.github.io/grok-bot-guia-instrucciones/starter/CONFIGURACION.md y configura el paquete inicial para mí. Muéstrame antes de cada paso lo que quieres instalar y no instales nada sin mi sí.

Tu bot descarga los archivos, ejecuta la autoprueba y después te propone paso a paso lo que va a configurar.

## Herramientas (carpeta `werkzeugkasten/`)

Todas las herramientas solo necesitan Python 3 (a partir de 3.9). Para una imagen PNG de la tarjeta de tareas hace falta además Pillow; si no, se genera un SVG. Los nombres de archivo están en alemán. Autoprueba: `bash werkzeugkasten/test_werkzeugkasten.sh` (resultado esperado: «Alle 39 Prüfungen bestanden.»).

| Herramienta | Para qué sirve | Más información |
|---|---|---|
| `status.py`, `karte.py` | Tarjeta de tareas: una pequeña imagen con todos los encargos abiertos | Volumen 1, cap. 10.2; volumen 2, apartado 1.2 |
| `postfach.py`, `postfach_hook.py` | Buzón de bots: una línea por aviso, actualiza la tarjeta de tareas | Volumen 2, apartado 1.2 |
| `protokoll.py` | Protocolo de texto común (START = inicio, FORTSCHRITT = avance, FERTIG = terminado, FRAGE = pregunta, FEHLER = error) con archivo histórico | Volumen 2, apartados 2.6 y 3.3 |
| `waechter_klein.py`, `waechter_schleife.sh` | Vigilante sin modelo de lenguaje: avisa de bloqueos, de tarjetas pendientes y de líneas importantes del protocolo; si hace falta, lanza un aviso de activación | Volumen 2, apartados 4.1 y 5.4 a 5.7 |
| `neu_im_ordner.py` | Comprueba sin modelo de lenguaje si hay algo nuevo en una carpeta (con modo de prueba) | Volumen 2, apartado 5.7 |
| `auftrag_bauen.py` | Componer un encargo con cinco partes, avisar de lo que falta | Volumen 1, cap. 4; volumen 2, apartado 4.3 |
| `zeitprotokoll.py` | Anotar la duración estimada y la real, encontrar valores de comparación | Volumen 1, cap. 10 |
| `pruefliste.py` | Recordar los párrafos ya revisados y, en la siguiente pasada, revisar solo lo nuevo | Volumen 2, apartado 8.5 |
| `vollstaendig.py` | Bloqueo contra las omisiones silenciosas: ¿está completo el plan de lectura? | Volumen 2, apartado 8.7 |
| `fundstelle.py` | Buscar en lugar de leer: resultados con número de línea y contexto | Volumen 2, apartado 6.4 |
| `abschnitt_lesen.py` | Leer solo el apartado necesario de un skill | Volumen 2, apartados 3.5 y 7.6 |
| `werkzeugkiste.py` | Directorio de todas las herramientas con su periodo de prueba y registro de errores | Volumen 2, apartados 6.1 y 6.5 |
| `zeichenbudget.py` | Comprobar la longitud de perfiles y memoria frente a un presupuesto | Volumen 2, apartados 3.3 y 7.7 |
| `regeln_faellig.py` | Encontrar reglas cuya fecha de revisión ha llegado | Volumen 2, apartado 7.4 |
| `messprotokoll.py` | Anotar el estado del límite semanal y comparar semanas | Volumen 2, apartados 1.6 y 5.7 |
| `break_even.py` | ¿Compensa una herramienta? Cálculo aproximado con valores propios | Volumen 2, apartado 6.6 |
| `spar_sammeln.py` | Recoger las líneas SPAR de los bots, sin modelo de lenguaje | Volumen 2, apartados 9.2 a 9.4 |

## Plantillas (carpeta `vorlagen/`)

| Archivo | Para qué sirve | Más información |
|---|---|---|
| `auftragsliste.md` | Lista de tareas del gestor de tareas | Volumen 1, cap. 10.1 |
| `hausregeln.md` | Normas de la casa con reglas estrictas y fecha de revisión | Volumen 1, cap. 6; volumen 2, apartado 7.4 |
| `spickzettel.md` | Chuleta por servicio | Volumen 2, apartado 6.5 |
| `uebergabe-brief.md` | Carta de entrega breve con punteros en lugar de contenidos | Volumen 2, apartados 3.4 y 3.5 |
| `protokoll-beispiel.txt` | Así es el protocolo común | Volumen 2, apartado 2.6 |

## Skills (carpeta `skills/`)

Plantillas de skills listas, que tu bot puede guardar como skill: sistema de tarjetas de tareas, vigilante sin modelo de lenguaje, protocolo común, protocolos a largo plazo y memoria, registro de mediciones del límite semanal, investigar primero y construir después.

## Seguridad

- Los scripts no envían nada ni borran nada. El protocolo solo se archiva, nunca se borra.
- La dirección de un aviso de activación (webhook) y su clave nunca van en un archivo, un chat o un documento, solo en variables de entorno (`WAECHTER_WEBHOOK_URL`, `WAECHTER_WEBHOOK_SECRET`).
- Todos los ejemplos y datos de prueba son inventados.

Licencia: MIT.
