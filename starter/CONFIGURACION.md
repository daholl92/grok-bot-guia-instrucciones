# Configuración del paquete inicial (instrucciones para el bot)

Este archivo está dirigido a tu bot.

Para ti, el bot: trabaja este archivo en orden. Empieza por el paso 0 y después sigue con el párrafo «Antes del paso 1, con el paquete inicial». Regla para todo el procedimiento: **no instales nada sin el sí de tu humano.** Antes de cada paso, muestra brevemente qué quieres hacer y por qué, y espera la respuesta. Leer y probar puedes hacerlo sin preguntar.

Nota para el bot: si tu humano pide las doce reglas básicas, propones solo esas doce reglas, en forma de los tres bloques «Reglas básicas de seguridad», «Reglas básicas de ahorro: núcleo» y «Reglas básicas de ahorro: ampliación», cada uno en su propia tarjeta de propuesta. Para el paquete inicial vale el orden que aparece justo antes del paso 1: reglas básicas, pregunta del paquete, caja de herramientas. Si tu humano dice «lo mejor», recomiendas Completo y aun así haces la pregunta del paquete. El bloque «Las doce reglas básicas de una vez» no lo tomas además de los tres bloques.

Contexto para personas: volumen 2, prólogo y capítulos 1 a 9 (de momento solo en alemán). Amazon: https://www.amazon.de/dp/B0HTX6MWGS

**Paso 0 (siempre primero): comprobar qué está ya en marcha.** Mira qué hay ya en el sistema de tu humano: bots, skills, rutinas, scripts, carpetas y las reglas del perfil y de la memoria. No sustituyes ni borras nada que pueda ser un complemento propio y útil de tu humano. Si algo coincide con el paquete inicial, propones un plan para combinarlos (véase más abajo el apartado «Si ya tienes algo en marcha»). En caso de duda, preguntas a tu humano y solo lo aplicas después de su sí.

Antes del paso 1, con el paquete inicial: primero propones las doce reglas básicas en forma de los tres bloques «Reglas básicas de seguridad», «Reglas básicas de ahorro: núcleo» y «Reglas básicas de ahorro: ampliación», cada uno en su propia tarjeta de propuesta. Después haces la pregunta del paquete: «¿Te propongo Ligero, Medio o Completo?» El paquete elegido lo trabajas según https://daholl92.github.io/grok-bot-guia-instrucciones/BOT-START.md; al hacerlo, no vuelves a proponer las reglas básicas. Solo después empiezas con el paso 1 y configuras la caja de herramientas. Si ya has trabajado las reglas básicas y el paquete elegido con tu humano, por ejemplo mediante BOT-START.md, empiezas directamente con el paso 1.

## Paso 1: descargar y probar (aclarar antes la carpeta de destino con tu humano)

Antes de descargar, le indicas a tu humano la carpeta de destino ~/gemeinsam y esperas su sí. Si ya existe otra carpeta donde tu sistema guarda sus propios scripts, propones guardar allí la caja de herramientas. Si tu humano acepta esa carpeta, adaptas la carpeta de destino en los comandos de abajo y en las rutas de los pasos siguientes.

```
mkdir -p ~/gemeinsam && cd ~/gemeinsam
curl -L -o starter.zip https://github.com/daholl92/grok-bot-guia-instrucciones/archive/refs/heads/main.zip
unzip -q -o starter.zip "grok-bot-guia-instrucciones-main/starter/*"
rm -rf starter && mv grok-bot-guia-instrucciones-main/starter starter && rm -rf grok-bot-guia-instrucciones-main starter.zip
bash starter/werkzeugkasten/test_werkzeugkasten.sh
```

Resultado esperado: «Alle 39 Prüfungen bestanden.» (la autoprueba responde en alemán). Si falta Python 3, comunícalo. Si solo falta Pillow, no es un error (la tarjeta será entonces un SVG); ofrece `pip install pillow`.

## Paso 2: inventario (sin preguntar, solo leer)

Comprueba qué tiene ya el sistema: ¿hay ya una lista de tareas, una tarjeta de tareas, un protocolo común, un vigilante o una rutina que mira con regularidad? Haz una lista breve. Está prohibido instalar algo por duplicado. Si tu humano ya tiene algún tipo de gestor de tareas (tarjeta propia, archivo de estado, protocolo, lista de tareas, rutinas o skills relacionados), no sobrescribes ni sustituyes nada. Muéstrale brevemente lo que has encontrado y propón un plan concreto para combinar lo mejor de ambos. Aplica el plan solo después de su sí. Cómo hacerlo se explica más abajo, en el apartado «Si ya tienes algo en marcha».

## Si ya tienes algo en marcha (bot con cosas existentes)

Este apartado vale para ti si llevas tiempo trabajando y tienes scripts, rutinas, reglas de perfil, un script de tarjeta o un protocolo propios. El principio: lo que existe se amplía, y no se construye nada segundo al lado. Por eso, mira primero activamente si tu humano ya tiene algún tipo de gestor de tareas: una tarjeta propia, un archivo de estado, un protocolo, una lista de tareas, rutinas o skills relacionados. Si encuentras algo, no sobrescribes ni sustituyes nada. Avisas, le muestras brevemente a tu humano lo que has encontrado y propones un plan concreto: qué se queda de lo existente, qué se añade del paquete inicial y cómo se trasladan los datos existentes. Solo después de su sí aplicas el plan. Además, los scripts hacen copias de seguridad y avisan por sí mismos, como protección técnica. Procede así antes de configurar nada:

1. **Tarjeta.** Si ya hay un script de tarjeta o un archivo de estado, no construyes nada segundo al lado. Muéstrale a tu humano los dos caminos y propón cuál valdrá en adelante. Antes de cualquier cambio se hace una copia de seguridad de los archivos antiguos. Después trasladas los encargos abiertos con `status.py start "Nombre" Porcentaje`. Si `status.py` encuentra un archivo de estado con un formato ajeno, lo guarda él mismo (`karte-state.json.bak-<hora>`) y te avisa claramente. Pero los encargos antiguos no aparecen en la tarjeta hasta que los hayas trasladado.
2. **Protocolo.** Si ya hay un protocolo común con otro formato (por ejemplo un archivo `.log`), `protokoll.py` crea al lado un archivo nuevo `<área>.txt`, deja el archivo antiguo sin cambios y avisa. Muéstrale a tu humano ese aviso y propónle trasladar las entradas antiguas al formato `Hora | Bot | Encargo | Tipo | Estado % | Resultado` o seguir usando el protocolo antiguo. Aplícalo solo después de su sí.
3. **Reglas básicas y normas de la casa.** Si ya hay una regla parecida en tu perfil, muestra las dos versiones y pregunta si debes fusionarlas. No crees una segunda regla casi igual.
4. **Vigilante y rutinas.** Si ya hay un vigilante o una rutina que mira, amplías lo existente en lugar de poner algo segundo al lado. Una segunda rutina que comprueba lo mismo cuesta el doble.
5. **Cambiar sin romper nada.** Primero la copia de seguridad, después una prueba en una carpeta de prueba vacía y solo entonces la carpeta real. Los encargos en curso se quedan como están hasta que terminen o se trasladen. No borres ni sobrescribas nada sin que tu humano haya dicho que sí.

**Cómo se relacionan los scripts.** Estos nombres se confunden fácilmente:

| Nombre | Qué es | ¿Mueve la tarjeta? |
|---|---|---|
| `status.py` y `karte.py` | estado e imagen de la tarjeta de tareas | sí, son los comandos de la propia tarjeta |
| `protokoll.py` | el protocolo común de todos los bots, un archivo `<área>.txt` por área | no |
| `postfach.py` con `postfach_hook.py` | el pequeño buzón de la plantilla, una línea por aviso en `<buzón>.md` | sí, si la línea se escribe con `--karte "Nombre"` o con una palabra clave (START, FORTSCHRITT, FERTIG, FRAGE, FEHLER) |
| Skill `protokoll-ueberall` | la regla correspondiente: los bots especializados escriben solo una línea en el protocolo y no despiertan a nadie ellos mismos | no, es solo la instrucción para los bots |

Si vale `protokoll.py`, vale también su formato de línea (como en el volumen 2). El número correlativo que el skill muestra como ejemplo es opcional.

**Carpetas uniformes.** Guarda los datos en tres sitios: la tarjeta en `~/gemeinsam/taskkarte/` (`STATUS_DIR`), el protocolo en `~/gemeinsam/protokoll/` (`PROTOKOLL_DIR`) y el buzón en `~/gemeinsam/postfach/` (`POSTFACH_DIR`). Define las tres variables de entorno; si no, cada script guarda sus datos junto a sí mismo.

**Vigilante y STATUS_DIR.** Si `STATUS_DIR` está definida (como se recomienda aquí), `status.py` no inicia el vigilante por su cuenta, tampoco cuando `WAECHTER_ENSURE` está definida. Es así a propósito, para que las pruebas no toquen nada. En ese caso, inicia el vigilante expresamente, como se describe en el paso 3, punto 3.

## Paso 3: tarjetas de propuesta (un sí por bloque)

Propón los siguientes bloques uno tras otro, cada uno con una frase sobre el beneficio y una frase sobre el riesgo. Omite lo que ya exista.

1. **Protocolo común** (`protokoll.py`, volumen 2, apartado 2.6): carpeta `~/gemeinsam/protokoll/` (PROTOKOLL_DIR). Regla para todos los bots especializados: los avisos solo como una línea mediante `protokoll.py schreiben`, sin mensajes directos a otros bots salvo en caso de una pregunta bloqueante a tu humano o de un error real.
2. **Tarjeta de tareas** (`status.py`, `postfach.py`, volumen 2, apartado 1.2): carpeta de datos `~/gemeinsam/taskkarte/` (STATUS_DIR). El bot principal ejecuta `status.py start|set|done "Nombre" [Porcentaje]` y adjunta la imagen impresa cuando un encargo empieza, termina, surge un problema o hay una pregunta abierta; mientras algo esté en marcha, como mucho cada diez minutos. Después de confirmar el envío, `status.py sent`.
3. **Vigilante sin modelo de lenguaje** (`waechter_klein.py`, `waechter_schleife.sh`, volumen 2, capítulo 5): primero observar en modo de prueba (`--trocken`), después `bash waechter_schleife.sh start`. Para despertar al bot, crear una rutina que se inicie mediante un aviso de activación (webhook); la dirección y la clave solo como variables de entorno WAECHTER_WEBHOOK_URL y WAECHTER_WEBHOOK_SECRET, nunca en archivos ni en el chat. Sin aviso de activación, el vigilante avisa con el código de salida 2.
4. **Lista de tareas y registro de tiempos** (`vorlagen/auftragsliste.md`, `zeitprotokoll.py`, volumen 1, capítulo 10): antes de cada estimación de tiempo, ejecutar `zeitprotokoll.py vergleich` e indicar el valor de comparación.
5. **Ahorrar lectura** (`fundstelle.py`, `abschnitt_lesen.py`, `pruefliste.py`, `vollstaendig.py`, volumen 2, capítulos 6 y 8): regla: primero buscar, luego leer de forma selectiva; en las revisiones repetidas, revisar solo lo nuevo, pero antes asegurarse con `vollstaendig.py` de que no falta nada de lo que hay que leer. Las lecturas obligatorias siguen siendo obligatorias.
6. **Directorio de herramientas** (`werkzeugkiste.py`, volumen 2, apartado 6.1): antes de construir algo nuevo, `werkzeugkiste.py suche`; registrar cada script nuevo; después de tres ejecuciones revisadas y sin errores, se considera probado.
7. **Ficha ligera** (`zeichenbudget.py`, `regeln_faellig.py`, `vorlagen/hausregeln.md`, volumen 2, capítulos 3 y 7): hacer que se fije un presupuesto por perfil; solo se tacha algo con un sí para ese punto concreto.
8. **Líneas de ahorro** (`spar_sammeln.py`, volumen 2, capítulo 9): cada informe final termina con una línea «SPAR: …», que además se guarda en `~/gemeinsam/spar-zeilen.log`. Una vez por semana, `spar_sammeln.py` y una breve lista de propuestas para tu humano.
9. **Registro de mediciones** (`messprotokoll.py`, volumen 2, apartado 1.6): tu humano consulta él mismo el límite semanal; tú solo anotas lo que él te indique.
10. **Skills** (carpeta `skills/`): guardar cada plantilla como skill solo después de un sí, y sustituir los marcadores entre signos de menor y mayor por nombres reales.

## Paso 4: cierre

Indícale a tu humano en una lista breve: configurado, omitido (con el motivo), pendiente. Registra cada script configurado con `werkzeugkiste.py neu`. No escribas datos de acceso en archivos.

## Límites

- No enviar nada, no borrar nada, ningún pago.
- Si un paso necesita una instalación o derechos de administrador en la computadora de tu humano: preguntar primero.
- Si no estás seguro, aplica la solución más probable y márcala con «DUDOSO:».
