# Igual nos entendemos

Glosario colaborativo del habla argentina. Nació de una charla entre amigos sobre palabras que entendemos aunque las usemos poco, las distintas maneras de nombrar lo mismo y los dichos que cambian según la provincia o el grupo.

Podés buscar por **expresión**, por **lo que querés decir** o por **lugar**. Por ejemplo, *llanta* puede referirse a una zapatilla y *picar llanta* quiere decir irse en registros de Córdoba. Para aceptar una propuesta, el glosario reúne *dale*, *de una* y *meta*.

## Archivos

| Archivo | Contenido |
| --- | --- |
| [Glosario general](data/glosario_argentino.csv) | 337 entradas con definiciones, ejemplos, equivalentes y fuentes cuando están disponibles. Cada fila representa una forma en un sentido concreto. |
| [Índice regional](data/glosario_por_provincia.csv) | 112 registros geográficos con al menos uno en cada una de las 23 provincias. Una acepción puede aparecer varias veces si tiene evidencia en distintos lugares. |

Los dos CSV están en UTF-8 y usan coma como separador. Se pueden abrir en una planilla o importar como datos. Si la planilla muestra todo en una sola columna, elegí coma como delimitador al importar.

## Visor interactivo

Abrí [index.html](index.html) en el navegador y usá **Cargar CSV** para elegir los dos archivos de `data/`. La vista **Cobertura** permite ver qué temas tienen menos acepciones, cuáles están por validar y dónde faltan fuentes, registros regionales o datos de consulta.

Cada resultado muestra la frase de la columna `ejemplo`. Si filtrás por un lugar con un ejemplo propio en el índice regional, el listado muestra ese uso.

Para que el visor lea los CSV del proyecto cada vez que recargás la página, levantá un servidor local desde la raíz del repo y abrí [http://127.0.0.1:8765](http://127.0.0.1:8765).

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

## Cómo leer el glosario

| Columnas | Qué guardan |
| --- | --- |
| `id` | Identificador estable de cada entrada. El índice regional usa el mismo `id` para vincular cada registro a su acepción. |
| `id_concepto` | Agrupa maneras de expresar una idea. Por ejemplo, `irse` reúne *tomarse el palo*, *rajarse* y *picar llanta*. Las definiciones muestran los matices de cada forma. |
| `forma`, `lema` | La expresión que se registra y la forma bajo la que se agrupa. Por ejemplo, *culiau* se agrupa bajo *culiado*. |
| `equivalente`, `definicion`, `ejemplo` | Una manera llana de decirlo, una explicación del sentido y una frase para ver cómo funciona. Los ejemplos ilustran el uso. Para ver un testimonio o una cita, consultá la fuente de la fila. |
| `tipo`, `tema`, `registro` | Clase de entrada, tema y nivel de uso, como coloquial, general, jerga o vulgar. |
| `zona_documentada`, `nota` | Lugar documentado y detalles de uso, como el tono, una grafía alternativa o la fecha de un registro histórico. |
| `estado`, `fuente`, `url_fuente` | `documentado` señala una entrada respaldada por una fuente. `aportado` identifica aportes de la charla original con su procedencia. `por_validar` indica una entrada pendiente de contrastar. Puede incluir una fuente histórica o parcial y una nota sobre lo que falta verificar. |
| `n_consultados`, `n_la_usan`, `n_la_reconocen` | Conteos opcionales de una misma consulta. Si de ocho personas dos dicen *lompa* y siete reconocen ese sentido, se carga `8`, `2` y `7`. Un campo vacío indica que el dato todavía falta. |

El índice añade `provincia`, `localidad`, `region` y `tipo_evidencia`. Cuando la fuente ubica una voz en una región amplia, como el Noroeste argentino, el registro usa `region`. Una ubicación indica dónde se documentó esa acepción. La misma expresión puede circular en otros lugares.

## Cómo sumar una entrada

1. Buscá la expresión en `forma` y `lema`. Si ya aparece con otro sentido, agregá una fila con un `id` nuevo. Por ejemplo, *ser careta* y *estar careta* llevan definiciones propias.
2. Si la idea ya tiene un `id_concepto`, reutilizalo para que las variantes se puedan encontrar juntas. Conservá la grafía de la forma aportada y usá `lema` para agruparla cuando corresponda.
3. Escribí una definición y un ejemplo breve. Sumá la fuente más directa que tengas y registrá la zona con el detalle que permita la evidencia. Si la entrada todavía requiere contraste, marcala como `por_validar`.
4. Cuando haya evidencia geográfica, agregá al índice una fila con el mismo `id` del glosario y la fuente de ese lugar. Si el testimonio es histórico, anotá el año o período.

Para una consulta entre hablantes, empezá con «¿Cómo le decís a esto?» para que salgan variantes espontáneas. Después mostrá la expresión y preguntá «¿Qué significa?» y «¿Vos la usás?». Eso permite registrar por separado qué dice el grupo y qué entiende.
