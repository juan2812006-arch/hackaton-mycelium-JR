# Lo prometido es deuda

**Equipo J&R · Hackathon Mycelium 2026 · Reto «Comienza con tu segundo cerebro» · Área de Finanzas**

| | |
|---|---|
| **Demo** | https://claude.ai/artifact/6N7C1TW3EjZcBr3c341mdT |
| **Pitch** | https://youtu.be/gHfEs6luejo |

**Cómo abrir la demo.** Sin sesión en Claude, la demo abre en modo guion: el recorrido completo funciona con el chat de ejemplo de Grano de Oro. Con una sesión iniciada en claude.ai, en Chrome, se activa la IA en vivo, que lee cualquier chat pegado, un archivo .txt o una captura, y la voz de Myko. El [video del pitch](https://youtu.be/gHfEs6luejo) muestra este modo en vivo.

**Versión final (Demo Day, 1 de diciembre).** La IA en vivo acepta una promesa escrita a mano, sin la fecha ni la hora del mensaje de WhatsApp, como la que escribiría alguien del jurado en el chat de la llamada. Por ejemplo, una promesa de Vida Sana baja la cartera sin fecha de $9M a $6,7M. Las flechas del teclado recorren la demo, la tecla L abre el panel «En vivo» y la tecla F activa la pantalla completa.

> Prototipo conceptual. Andina Alimentos, sus personas y todas las cifras son ficticias. Los personajes y la marca son del kit que Mycelium entregó para el hackathon.

**¿Usamos herramientas no-code?** No. La aplicación es código propio en HTML, CSS y JavaScript, escrito con Claude Code y publicado como página de Claude (Artifact).

## La idea

En una pyme, las promesas de pago viven en el WhatsApp de ventas, de bodega o de la dueña, y Finanzas cobra sin verlas. En la demo, Martín está por enviar un cobro firme por una factura vencida de $6,2M. No sabe que el cliente ya le prometió a Sofía, de ventas, un abono de $3M para el lunes 30.

«Lo prometido es deuda» convierte cada promesa en una pieza de memoria del cerebro de Mycelium, con su cita textual y su fuente. El primer día revela que de $38M vencidos, $26M ya tenían fecha comprometida en WhatsApp. Desde ahí, la misma memoria corrige cobros, decisiones de crédito y la proyección de caja.

## Flujos

### Primer ingreso

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, BlinkMacSystemFont, Segoe UI, Helvetica, Arial, sans-serif","fontSize":"15px","lineColor":"#8A9183","edgeLabelBackground":"#FAF8F2"}}}%%
flowchart LR
  A["<b>Permiso</b><br>Myko escribe por WhatsApp<br>y pide solo lectura"]
  B["<b>Lectura</b><br>correo, Drive<br>y grupos de WhatsApp"]
  C["<b>Entrevista</b><br>5 preguntas, cada una<br>con su sospecha y fuente"]
  D["<b>Mapa del área</b><br>dónde vive cada dato<br>y qué ve cada área"]
  E["<b>Hallazgo del día 1</b><br>$38M vencidos<br>$26M con fecha<br>$12M sin fecha"]
  A --> B --> C --> D --> E
  classDef step fill:#EEF1E8,stroke:#6B7D57,color:#15140F
  classDef key fill:#15293B,stroke:#15293B,color:#FFFFFF
  class A,B,C,D step
  class E key
```

Martín responde con su voz o con respuestas sugeridas, y Myko le habla en español de Colombia. En el prototipo, la lectura de las fuentes del primer día está ilustrada con datos ficticios. La lectura real con IA ocurre en el panel «En vivo».

### Uso diario · el cobro que cambió

Este es el recorrido principal de la demo.

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, BlinkMacSystemFont, Segoe UI, Helvetica, Arial, sans-serif","fontSize":"15px","lineColor":"#8A9183","edgeLabelBackground":"#FAF8F2"}}}%%
flowchart TB
  subgraph L["1 · Leer en el panel En vivo"]
    direction LR
    chat["Chat de Grano de Oro<br>texto, .txt o captura"] --> ia["Claude extrae<br>las promesas con su cita"] --> val{"¿Factura, monto,<br>fecha y cita<br>coinciden?"}
    val -- no --> pend["Queda como pendiente<br>sin cambiar cifras"]
  end
  subgraph R["2 · Agregar al cerebro"]
    direction LR
    add["Promesa de $3M<br>para el lunes 30"] --> c1["Cartera sin fecha<br>$12M → $9M"]
    add --> c2["Mínimo de caja<br>$41,24M → $41,99M"]
    add --> c3["Sofía ve a Grano de Oro<br>en amarillo, con promesa"]
  end
  subgraph D["3 · Decidir en la Bandeja"]
    direction LR
    bor["Borrador actualizado<br>abono de $3M<br>$3,2M por acordar"] --> ok["Martín edita y aprueba<br>nada sale sin su sí"]
  end
  L -- sí --> R --> D
  classDef step fill:#EEF1E8,stroke:#6B7D57,color:#15140F
  classDef ai fill:#D4F5EE,stroke:#0F9F86,color:#06352D
  classDef key fill:#15293B,stroke:#15293B,color:#FFFFFF
  classDef warn fill:#F6E7E3,stroke:#9F4937,color:#5A2318
  class chat,add,c1,c2,c3,bor step
  class ia,val ai
  class ok key
  class pend warn
  style L fill:#FAF8F2,stroke:#C9C4B2,color:#15140F
  style R fill:#FAF8F2,stroke:#C9C4B2,color:#15140F
  style D fill:#FAF8F2,stroke:#C9C4B2,color:#15140F
```

### Las preguntas de cada día

| Quién pregunta | Pregunta | Qué cruza Mycelium | Qué deja listo |
|---|---|---|---|
| Martín | «¿Quién nos debe y quién prometió pagar?» | Hoja de cartera, promesas y cuánto cumple cada cliente | Recordatorios con el tono justo. A veces la recomendación es no escribir |
| Martín | «¿Le damos 60 días de crédito a Hotel Casa Verde?» | Política de crédito, decisión del comité y lista de precios | Propuesta a 30 días y borrador de excepción para que decida Laura |
| Martín | «Prepárame el flujo de caja de diciembre» | Caja, nómina, primas y promesas ponderadas | Proyección semanal con alerta bajo $40M y resumen para el comité |
| Sofía, de ventas | «¿Grano de Oro está al día?» | La regla de respuesta para Ventas | Semáforo y recomendación, sin montos ni facturas |

Mycelium no comparte los datos de Finanzas con otras áreas. Comparte respuestas, según reglas por pregunta.

## Arquitectura

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"-apple-system, BlinkMacSystemFont, Segoe UI, Helvetica, Arial, sans-serif","fontSize":"15px","lineColor":"#8A9183","edgeLabelBackground":"#FAF8F2"}}}%%
flowchart TB
  subgraph WEB["Página publicada en claude.ai · un archivo HTML, sin servidor"]
    direction LR
    w["Chat de WhatsApp<br>texto, .txt o captura"] --> s["<b>Claude</b><br>extrae hallazgos<br>en JSON"] --> val{"Validación<br>contra la<br>cartera"} --> st["<b>Estado</b><br>de la sesión"]
    data[("Cartera y caja<br>ficticias")] --> val
    st --> v1["Lo prometido<br>$12M → $9M sin fecha"]
    st --> v2["Bandeja<br>borrador actualizado"]
    st --> v3["Flujo de caja<br>promesa ponderada"]
    st --> v4["Lo que ve Sofía<br>semáforo sin montos"]
  end
  subgraph CC["Claude Code"]
    direction LR
    k1["Chats exportados<br>y CSV de cartera"] --> k["Skill<br><b>/lo-prometido</b>"] --> vault[("Vault de Markdown<br>una nota por promesa")]
  end
  WEB ~~~ CC
  classDef step fill:#EEF1E8,stroke:#6B7D57,color:#15140F
  classDef ai fill:#D4F5EE,stroke:#0F9F86,color:#06352D
  classDef key fill:#15293B,stroke:#15293B,color:#FFFFFF
  class w,data,v1,v2,v3,v4,k1 step
  class s,val,k ai
  class st,vault key
  style WEB fill:#FAF8F2,stroke:#C9C4B2,color:#15140F
  style CC fill:#FAF8F2,stroke:#C9C4B2,color:#15140F
```

| Pieza | Qué hace |
|---|---|
| **Interfaz** | Un archivo HTML con CSS y JavaScript, sin frameworks ni servidor. Funciona en escritorio y celular |
| **Extracción con IA** | La capacidad `sample` envía el chat o la captura a Claude, que responde en JSON con cada hallazgo marcado como promesa, pago parcial o evasiva. «Lo estamos revisando» cuenta como evasiva |
| **Validación** | Una promesa se registra solo si la factura y el cliente existen en la cartera, el monto no supera la deuda, la fecha es válida y la cita aparece textual en el chat |
| **Estado** | Al registrar una promesa se actualizan juntos el resumen de cartera, la Bandeja, la caja y la respuesta a Sofía. Vive en la sesión del navegador |
| **Voz** | `tts` da voz a Myko y `dictation` permite responder la entrevista o dictar una promesa |
| **Modo guion** | Sin conexión, la página reproduce el ejemplo de Grano de Oro sin IA. Es el respaldo del pitch |
| **Skill `/lo-prometido`** | Corre en Claude Code con el formato de AI Brain Starter. Lee chats exportados y el CSV, y guarda una nota por promesa. Con 6 chats de ejemplo da $29M con fecha y $9M sin fecha, igual que la página |

### La promesa como memoria

```yaml
type: promesa
cliente: Cafetería Grano de Oro
factura: FAC-0987
monto: 3000000
fecha_prometida: 2026-11-30
prometido_por: Felipe Arango
recibido_por: Sofía (ventas)
cita: "El lunes 30 te transfiero 3 millones y el resto en diciembre"
provenance:
  - source_type: whatsapp
confidence: 0.9
last_verified: 2026-11-24
```

`provenance`, `confidence` y `last_verified` siguen el contrato de memoria tipada de AI Brain Starter. Así, una promesa se consulta y se verifica como cualquier otro dato del cerebro.

## Privacidad y control

- Myko pide solo permisos de lectura.
- Ningún mensaje sale hacia un cliente sin la aprobación de Martín.
- Solo Finanzas y la dirección ven montos. Ventas recibe un semáforo y Operaciones un «sí» o un «pausar».
- En la página publicada, la extracción usa la cuenta de Claude de quien la abre.

## Cómo llega a Mycelium

La única pieza nueva es **la promesa**. Todo lo demás ya existe en Mycelium: Pregúntale, la Bandeja, Amanita para permisos y registro, Reishi para la caja, y la entrevista y la memoria tipada de AI Brain Starter.

Proponemos un piloto de dos semanas con una pyme real, a partir de un chat exportado y el CSV de cartera. Mediríamos las promesas encontradas, los recordatorios evitados, los días de cartera y las horas de cobranza.
