---
name: messprotokoll-wochenlimit
description: Lleva un registro de mediciones uniforme del límite semanal (estado antes y después de encargos grandes, un solo cambio cada vez, conocer el ruido), para comprobar las medidas de ahorro con valores propios. Usar cuando haya que medir o comparar el consumo, cuando una medida deba surtir efecto, cuando empiece o termine un encargo grande, o cuando alguien pregunte cuánto cuesta un encargo.
license: MIT
compatibility: Cualquier sistema con un indicador del límite semanal o del presupuesto en porcentaje. Solo hace falta un archivo de texto.
metadata:
  version: "1.0"
  sprache: es
---

# Registro de mediciones del límite semanal

Una línea medida vale más que cualquier estimación. Los bots estiman mal el esfuerzo, porque no ven su propio consumo. Sin un valor de partida no se ve ningún efecto. Este registro es un simple archivo de texto.

## Cuándo vale este skill (si → entonces)

| Si… | entonces… |
|---|---|
| empieza un encargo grande | línea «Inicio» con el estado del límite semanal |
| termina el encargo | línea «Fin» con el estado |
| una vez por semana (día fijo) | línea «Estado semanal» |
| algo especial funciona en paralelo | línea «Suceso» con nota |
| introduces una medida de ahorro | línea «Cambio de ahorro», medir antes y después |
| alguien pregunta «¿Cuánto va a costar esto?» | respuesta a partir de líneas propias de encargos parecidos, no de una estimación |
| un encargo probablemente se quede por debajo de un punto porcentual | no medirlo por separado; agrupar varios parecidos o usar el estado semanal |

## Formato

Una línea con cinco campos, separados por punto y coma:

```
<FECHA>;<HORA>;<TIPO>;<ESTADO_PORCENTAJE>;<NOTA>
```

- `<TIPO>`: Estado semanal, Inicio, Fin, Suceso o Cambio de ahorro
- `<ESTADO_PORCENTAJE>`: estado del límite semanal, tal como lo indica el indicador
- La hora la anota el propio bot; así se obtiene de paso la duración. El estado lo indica el humano, porque el bot no puede verlo.

Ejemplos (valores inventados):

```
2026-03-02;09:05;Estado semanal;12,0;Comienzo de semana
2026-03-02;09:30;Inicio;12,4;Borrador de informe A, nada más activo
2026-03-02;10:10;Fin;14,1;Borrador de informe A terminado
2026-03-04;14:00;Cambio de ahorro;31,0;Rutina X de cada hora a diaria
```

## Tres reglas

1. **Siempre un solo encargo.** Si hay trabajo en paralelo, una línea mide todo el sistema. Deja que el encargo funcione solo si es posible; si no, anota la simultaneidad en la nota.
2. **Comparar lo mismo con lo mismo.** Encargos del mismo tipo y de tamaño parecido.
3. **Siempre un solo cambio.** Cambiar una cosa y medir.

## Ruido

El indicador solo tiene pocos decimales y sube incluso sin que hagas nada, porque las rutinas y otros bots siguen funcionando. Mide una vez un rato tranquilo sin trabajo para ver la oscilación. Una diferencia menor que esa oscilación no es un efecto. Regla general: una cifra solo demuestra lo que es mayor que su propio ruido.

## Pasos

1. **Crear el archivo.** Pídeselo una sola vez al bot principal: «Crea el archivo `<REGISTRO_MEDICIONES>.log` y guarda esta regla: en cada encargo que yo marque como medición, anota una línea de inicio y otra de fin con el formato <FECHA>;<HORA>;<TIPO>;<ESTADO_PORCENTAJE>;<NOTA>. El estado te lo digo yo.»
2. **Incluir el estado en tus mensajes.** «Empieza <ENCARGO>. Anota antes: límite semanal <ESTADO> %.» Eso ahorra una llamada adicional.
3. **Reunir valores de partida** antes de cambiar algo, durante al menos una semana normal.
4. **Introducir una medida**, escribir la línea «Cambio de ahorro» y después medir una semana comparable.
5. **Evaluar:** ¿se ve una diferencia notable, mayor que el ruido? Entonces se mantiene. Si no, se retira o se sigue observando.

## Límites

- Cuántos tokens representa un punto porcentual puede cambiar, por ejemplo tras cambios del proveedor. Compara solo valores que hayas medido tú mismo en condiciones parecidas y en fechas cercanas.
- El registro mide toda la cuenta, no bots concretos. Para el consumo por bot, usa el resumen de tu sistema.
- Un bot solo puede estimar el esfuerzo a grandes rasgos. Puede dar la estimación, pero como estimación.
