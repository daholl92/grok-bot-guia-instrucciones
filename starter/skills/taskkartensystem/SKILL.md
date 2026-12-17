---
name: taskkartensystem
description: Introduce una tarjeta de tareas (resumen de los encargos en curso con barra de porcentaje, nota de fase, señales de espera y de pausa) y un ritmo de diez minutos, para que los encargos bloqueados o demasiado caros se detecten pronto. Usar cuando varios encargos o bots trabajen en paralelo, cuando un encargo dure más de unos minutos, cuando el humano quiera saber «qué está en marcha ahora», o cuando un encargo empiece, termine, se bloquee o necesite una decisión. La tarjeta es un resumen, no una medida de ahorro.
license: MIT
compatibility: Python 3.9+, solo biblioteca estándar. Pillow es opcional (PNG); sin Pillow se genera una tarjeta SVG.
metadata:
  version: "1.0"
  sprache: es
---

# Sistema de tarjetas de tareas

Finalidad: visión de conjunto. El humano y el bot principal ven de un vistazo qué encargos están en marcha, cuáles están atascados y cuáles cuestan bastante más tiempo o consumo de lo previsto. La tarjeta no ahorra por sí sola; no sustituye ninguna regla de ahorro. Aun así, quien interviene pronto suele ahorrar de forma notable, porque los bloqueos no siguen funcionando durante horas.

## Cuándo vale este skill (si → entonces)

| Si… | entonces… |
|---|---|
| empieza un encargo (también una pequeña corrección o trabajo propio del bot principal) | crear la línea con `status.py start` antes de empezar el trabajo o pasarlo a otro |
| hay un avance comprobado (resultado parcial, archivo revisado) | `set` o una línea de protocolo con `--karte`; subir el porcentaje solo por trabajo comprobado |
| se añade trabajo | ajustar la estimación y bajar el porcentaje con honestidad, no quedarse en el 99 % |
| se espera una decisión o un mensaje del humano | `wait` con un motivo claro («espera: …») |
| un encargo está detenido a propósito | `halt`, más tarde `weiter`; no `pause` (oculta la línea) |
| un encargo está terminado | `done`; las líneas terminadas no se vuelven a abrir |
| al menos un encargo está activo | enviar una tarjeta actual como muy tarde cada diez minutos (ajustable) |
| aparece `INHALT_UNVERAENDERT` | no volver a enviar la tarjeta, salvo por la obligación del ritmo o como recordatorio cuando algo espera |
| aparece `STALE` | revisar el encargo: si está bloqueado, preguntar o reiniciarlo; si no, `note` con el estado |
| se envía una imagen | decir brevemente qué muestra y si el humano debe hacer algo («solo para tu información, no hay nada que hacer») |

## Pasos

1. **Configurar.** Copiar la carpeta `werkzeugkasten/` del paquete inicial a un lugar donde se pueda escribir. Definir `STATUS_DIR` en una carpeta de datos, p. ej., `export STATUS_DIR="$HOME/gemeinsam/taskkarte"`. Ejecutar la autoprueba: `./werkzeugkasten/test_werkzeugkasten.sh`.
2. **Crear el encargo.** `python3 status.py start "<ENCARGO>" 10`. El nombre es breve y estable, porque es la clave.
3. **Anotar la fase.** `python3 status.py note "<ENCARGO>" "Fase: borrador, faltan imágenes"`. Una nota idéntica avisa `NOTE_UNVERAENDERT` y no reinicia nada.
4. **Comunicar el avance.** O bien `status.py set "<ENCARGO>" 40`, o bien mediante el protocolo: `python3 postfach.py post <BUZÓN> <NOMBRE_BOT> --karte "<ENCARGO>" "FORTSCHRITT 40 % Parte A revisada"`. El script adicional `postfach_hook.py` solo evalúa líneas expresas: una palabra clave (START, FORTSCHRITT, FERTIG, FEHLER o PROBLEMA, FRAGE) o `--karte`/`--id`. Un porcentaje en el texto corrido sin ninguna de las dos cosas no cuenta. Con `--karte` o `--id` el encargo queda claro; sin indicación, el hook intenta encontrar el nombre en el texto y se salta la línea si no es inequívoco.
5. **Enviar la tarjeta.** La última línea de salida de `status.py` es la ruta de la imagen (PNG o SVG). Adjuntar la imagen al mensaje. Solo después de confirmar la entrega: `python3 status.py sent`. El vigilante comprueba esta marca, no el simple hecho de dibujar la imagen.
6. **Cierre.** `FERTIG` mediante el protocolo con `--karte` marca el encargo como terminado y escribe una entrada en `karte-fertig-queue.jsonl`. Un webhook solo se dispara si `FERTIG_WEBHOOK_URL` está definida.

## Reglas

- Cada encargo va a la tarjeta, también los pequeños. Los encargos permanentes con ejecución automática fija, no.
- Líneas nuevas solo con `start`. Un `set` sobre un nombre desconocido es un error, para que las erratas no creen líneas fantasma.
- Si todos los encargos abiertos están detenidos a propósito, no toca ninguna tarjeta del ritmo. Si solo hay encargos en espera, como mucho un recordatorio poco frecuente.
- El script adicional `postfach_hook.py` nunca adivina cuando encajan varios nombres de tarjeta. Por eso hay que indicar siempre `--karte`.
- Nunca escribir la dirección del webhook ni la clave en archivos, chats o prompts; solo como variable de entorno.
- La vigilancia solo funciona mientras haya encargos abiertos. Ninguna rutina adicional del modelo solo para mirar (véase el skill `waechter-ohne-sprachmodell`).

## Ejemplo

```bash
export STATUS_DIR="$HOME/gemeinsam/taskkarte"
python3 status.py start "Borrador-boletín" 10
python3 status.py note  "Borrador-boletín" "Fase: texto terminado, faltan imágenes"
python3 postfach.py post allgemein <NOMBRE_BOT> --karte "Borrador-boletín" "FORTSCHRITT 60 % Imágenes insertadas"
python3 status.py wait  "Borrador-boletín" "espera: tu decisión sobre la imagen de portada"
python3 postfach.py post allgemein <NOMBRE_BOT> --karte "Borrador-boletín" "FERTIG: el boletín está listo"
```

Respuesta al humano junto con la imagen: «Te adjunto la tarjeta; dos encargos están en marcha y uno espera tu decisión sobre la imagen de portada.»

## Límites

Un ritmo de diez minutos es una propuesta. Con encargos poco frecuentes y largos basta un valor mayor (`STALE_MINUTES`). La tarjeta muestra el estado, no un consumo medido; para eso, usar el registro de mediciones (skill `messprotokoll-wochenlimit`).
