# Lo prometido es deuda

**Equipo J&R · Hackathon Mycelium 2026 · Reto «Comienza con tu segundo cerebro» · Área de Finanzas**

| | |
|---|---|
| **Demo** | https://claude.ai/artifact/6N7C1TW3EjZcBr3c341mdT |
| **Pitch** | Pendiente de publicar |

> Prototipo conceptual. Andina Alimentos, sus personas y todas las cifras son ficticias. Los personajes y la marca son del kit que Mycelium entregó para el hackathon.

**¿Usamos herramientas no-code?** No. La aplicación es código propio en HTML, CSS y JavaScript, escrito con Claude Code y publicado como página de Claude (Artifact). Por eso entregamos este repositorio con la explicación de la aplicación, sus flujos y su arquitectura.

## El problema

En una pyme, las promesas de pago viven en el WhatsApp de ventas, de bodega o de la dueña. Finanzas no las ve y cobra a ciegas. En la demo, Martín (finanzas de Andina Alimentos) está por enviar un cobro firme por una factura vencida de $6,2M. Lo que no sabe es que el cliente ya le prometió a Sofía, de ventas, un abono de $3M para el lunes 30.

## La solución

Mycelium arranca con una entrevista en la que Myko lee las fuentes antes de preguntar. Después arma el mapa del área de Finanzas y encuentra las promesas de pago que nadie había anotado. De los $38M de cartera vencida, $26M tienen fecha comprometida en WhatsApp y $12M siguen sin fecha.

En el día a día, la promesa se vuelve una pieza nueva de memoria del cerebro, con su cita textual y su fuente. Esa misma memoria cambia tres decisiones:

1. **Cobranza.** Reishi ajusta el borrador para reconocer el abono y pedir fecha para el saldo. Martín revisa y aprueba. Nada se envía sin su sí.
2. **Crédito.** Ante «¿Le damos 60 días a Hotel Casa Verde?», cruza la política de crédito, el comité y la lista de precios.
3. **Caja.** La proyección de diciembre cuenta cada promesa según cuánto cumple ese cliente su palabra.

Además, Mycelium no comparte datos con las demás áreas, comparte respuestas. Si Sofía pregunta «¿Grano de Oro está al día?», recibe un semáforo y una recomendación, nunca montos ni facturas.

## Flujos

### 1. Primer ingreso: ¿cómo arranca?

```mermaid
flowchart LR
  A[Myko escribe por WhatsApp<br>y pide permiso de solo lectura] --> B[Lee correo, Drive<br>y grupos de WhatsApp]
  B --> C[Entrevista de 5 preguntas,<br>cada una con su sospecha y fuente]
  C --> D[Mapa del área:<br>dónde vive cada dato y qué falta]
  D --> E[Reglas para compartir:<br>respuestas, no datos]
  E --> F[Hallazgo del primer día:<br>$38M = $26M con fecha + $12M sin fecha]
```

La entrevista se puede responder con voz o con respuestas sugeridas. Myko habla con síntesis de voz en español de Colombia.

### 2. Uso diario: el cobro que cambió (recorrido principal de la demo)

```mermaid
sequenceDiagram
  actor M as Martín (Finanzas)
  participant V as Panel «En vivo»
  participant IA as Claude (extracción)
  participant R as Reglas de validación
  participant C as Cerebro (estado de la sesión)
  M->>V: Pega el chat de Grano de Oro, sube el .txt o una captura
  V->>IA: Busca promesas de pago
  IA-->>V: Hallazgos en JSON con tipo, cliente, factura, monto, fecha y cita
  V->>R: ¿La factura existe? ¿El monto y la fecha son válidos? ¿La cita está en el chat?
  R-->>M: Muestra la promesa con su cita y lo que falta
  M->>C: «Agregar al cerebro»
  C-->>M: Sin fecha: $12M → $9M · Proyección de caja ajustada
  M->>C: «Revisar el borrador de Grano de Oro»
  C-->>M: Borrador con abono de $3M el 30 de noviembre y $3,2M por acordar
  M->>C: Edita y aprueba el borrador
```

### 3. Los tres casos diarios y la gobernanza

| Pregunta real | Qué cruza Mycelium | Acción que deja lista |
|---|---|---|
| «¿Quién nos debe y quién prometió pagar?» | Hoja de cartera, promesas de WhatsApp y cuánto cumple cada cliente | Bandeja de recordatorios con el tono justo. A veces la recomendación es no escribir |
| «¿Le damos 60 días de crédito a Hotel Casa Verde?» | Política de crédito, decisión del comité y lista de precios | Propuesta a 30 días y borrador de excepción para que decida Laura |
| «Prepárame el flujo de caja de diciembre» | Caja, nómina y primas, más las promesas ponderadas | Proyección semanal, alerta bajo $40M y resumen para el comité |
| Sofía: «¿Grano de Oro está al día?» | Regla de respuesta para Ventas | Semáforo y recomendación, sin montos ni facturas |

## Arquitectura

```mermaid
flowchart TB
  subgraph Pagina["Página web (un solo archivo HTML)"]
    UI[13 pantallas: onboarding,<br>Bandeja, crédito, caja, gobernanza]
    Datos[Universo de datos ficticio:<br>cartera, clientes, caja]
    Val[Validación de hallazgos]
    Estado[Estado en memoria de la sesión]
  end
  subgraph Claude["Capacidades de la página en claude.ai"]
    S[sample: extracción con IA<br>de texto o captura]
    T[tts: voz de Myko]
    D[dictation: dictado]
  end
  subgraph Skill["Skill /lo-prometido en Claude Code"]
    K[Lee chats exportados<br>y el CSV de cartera]
    N[Escribe una nota por promesa<br>en un vault de Markdown]
  end
  UI --> S --> Val --> Estado --> UI
  UI --> T
  UI --> D
  Datos --> UI
  K --> N
```

### Componentes

- **Interfaz.** Un único archivo HTML con CSS y JavaScript sin frameworks. Funciona en escritorio y en celular. Usa las tipografías Schibsted Grotesk y Fragment Mono, y los personajes del kit de Mycelium incrustados en la página.
- **Datos.** Un universo ficticio coherente: $38M de cartera vencida en 7 facturas, 6 chats de ejemplo y una proyección de caja semanal. Todas las pantallas leen las mismas cifras.
- **IA en vivo.** En claude.ai la página usa la capacidad `sample` para enviar el chat o la captura a Claude con un prompt de extracción. La respuesta llega como JSON con hallazgos de tipo promesa, pago parcial o evasiva. «Lo estamos revisando» no cuenta como promesa.
- **Validación antes de registrar.** El código acepta una promesa solo si la factura y el cliente existen en la cartera, si el monto es positivo y no supera la deuda, si la fecha es válida y futura, y si la cita aparece textual en el chat. Lo que no cumple se muestra como pendiente y no cambia ninguna cifra.
- **Estado.** Al agregar una promesa se actualizan en la misma sesión el resumen de cartera, la Bandeja, la proyección de caja y la respuesta que recibe Sofía.
- **Voz y dictado.** Las capacidades `tts` y `dictation` de claude.ai dan voz a Myko en español de Colombia y permiten responder la entrevista o dictar una promesa.
- **Modo guion.** Sin conexión, la misma página reproduce el ejemplo de Grano de Oro sin IA. Sirve como respaldo durante el pitch.
- **Skill `/lo-prometido`.** Es una skill para Claude Code con el formato de AI Brain Starter. Lee chats exportados de WhatsApp y el CSV de cartera, cita cada promesa y guarda una nota por promesa en un vault. Nunca envía mensajes. Con los 6 chats de ejemplo da $29M con promesa y $9M sin promesa, las mismas cifras que la maqueta.

### La promesa como memoria del cerebro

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

Los últimos campos siguen el contrato de memoria tipada de AI Brain Starter, así que una promesa se puede consultar y verificar como cualquier otro dato del cerebro.

## Seguridad y privacidad

- Myko solo pide permisos de lectura. Ningún mensaje sale hacia un cliente sin la aprobación de Martín.
- Cada área recibe respuestas según reglas por pregunta. Ventas ve un semáforo, Operaciones un sí o un «pausar», y solo Finanzas y la dirección ven los montos.
- La IA no puede inventar. Si falta un dato, aparece como pendiente, por ejemplo «Falta la fecha del saldo».
- En la versión publicada, la extracción corre con la cuenta de Claude de quien abre la página.

## Cómo se implementaría en Mycelium

Solo se agrega una pieza nueva, **la promesa**. El resto reutiliza lo que Mycelium ya tiene: Pregúntale, la Bandeja, Amanita para permisos y registro, Reishi para la caja, y la entrevista y la memoria tipada de AI Brain Starter. El piloto propuesto dura dos semanas con una pyme real, a partir de un chat exportado y el CSV de cartera. Mide las promesas encontradas, los recordatorios evitados, los días de cartera y las horas de cobranza.

## Equipo

**J&R** · Hackathon Mycelium 2026
