---
type: Procedimiento
title: Cómo preparamos una propuesta de servicios
description: "El proceso actual de RM Tax para responder a una petición de servicios, de la petición a la firma"
owner: human:todoesdata
status: stable
stale_after: 2027-03-31
---

# Cómo preparamos una propuesta de servicios

Este es el proceso **tal como se hace hoy** en RM Tax. No es el proceso ideal: es el que el agente tiene que aprender a hacer. Mejorarlo es otra conversación.

## Los tres tipos de propuesta

| Tipo | Cuándo se usa | Idioma | Plantilla |
|---|---|---|---|
| **Sociedad** | Una sociedad que pide los servicios recurrentes: contabilidad, impuestos, societario, buzón electrónico y consultoría | Inglés | `despacho/plantillas/propuesta-sociedad-ingles.docx` |
| **Autónomo** | Una persona que empieza (o tiene) una actividad como autónomo | Castellano | `despacho/plantillas/propuesta-autonomo.docx` |
| **Establecimiento permanente** | Una sociedad extranjera que abre un establecimiento permanente en España: implantación y, después, contabilidad, impuestos y nóminas | Castellano | `despacho/plantillas/propuesta-establecimiento-permanente.docx` |

Si una petición no encaja en ninguno (por ejemplo, una sociedad que escribe en castellano, un no residente con inmuebles o una operación concreta), **no hay modelo**: el agente lo dice y una persona decide.

## El proceso, paso a paso

1. **Llega la petición por correo.** El cliente escribe indicando los servicios que necesita.
2. **Se toma como base la última propuesta enviada del mismo tipo.** No hay hoja de encargo aparte: se abre el último Word enviado y se adapta. En este repositorio, esas «últimas propuestas» están ya limpias y estandarizadas en `despacho/plantillas/`.
3. **Se adapta al cliente:**
   - lugar y fecha, destinatario y saludo;
   - nombre del cliente y a qué se dedica (o, en un establecimiento permanente, el país de la sociedad);
   - los servicios que pide: se quitan los apartados que no contrata, en los servicios y en los honorarios;
   - en la propuesta de sociedad, si está en **fase de inicio** o ya **en funcionamiento** (cambian varios párrafos);
   - los honorarios de cada apartado.
4. **Los honorarios** salen de la orientación de honorarios (`despacho/orientacion-de-honorarios.xlsx`, una hoja por tipo). Si no hay orientación, los pone un socio.
5. **Un solo documento.** La propuesta lleva al final un **anexo** con las cláusulas del contrato (`despacho/clausulas-generales.md`). Si el cliente la firma y la devuelve, el anexo entra en vigor y ya es el contrato.
6. **Se envía al cliente** con un correo breve.
7. **Si la acepta**, se le envían los formularios de protección de datos y de prevención del blanqueo de capitales, se abre la carpeta compartida y se gestiona el certificado digital y la domiciliación.
8. **Seguimiento:** la propuesta de sociedad en fase de inicio se revisa a los tres meses; la de establecimiento permanente, al año. Cada enero, las cuotas se actualizan con el IPC.

## Propuesta de sociedad: las dos situaciones de la plantilla

| | Fase de inicio (*start-up*) | Sociedad en funcionamiento |
|---|---|---|
| Párrafos marcados `[START-UP]` | Se dejan (sin la etiqueta) | Se quitan |
| Párrafo marcado `[ESTABLISHED COMPANY]` | Se quita | Se deja (sin la etiqueta) |
| Bloque V (consultoría) | Cortesía: no se cobra | Cuota fija o por horas |
| Importes | Orientación de honorarios | Los fija un socio |

### Si el cliente no contrata todos los bloques

- Se quitan los bloques que no contrata, en los servicios **y** en los honorarios, y se renumeran los que quedan.
- La consultoría de cortesía (bloque V) solo se incluye si contrata contabilidad, impuestos y societario (I, II y III), que son los que la absorben.
- En *Comprehensive figures*, en lugar de «If all the running services described above are hired (sections I. to V., both inclusive)», se escribe la suma de los bloques contratados: «The total monthly fee for the services described above would amount to EUR …».
- Los extras del bloque I (cuenta de resultados mensual y auditoría) solo aparecen si se contrata el bloque I.

## Propuesta de autónomo

- El **tratamiento y el género** se adaptan a la persona: `{{tratamiento}}` (D. o Dña.), `{{saludo}}` («Muy Sr. nuestro:» o «Muy Sra. nuestra:»), `{{autonomo_a}}` (autónomo o autónoma) y `{{trabajador_a}}` (trabajador o trabajadora).
- Si ya está dada de alta, se quita el apartado I y su honorario.
- Incluye los requerimientos de información y la asesoría tributaria básica; lo complejo se factura por horas.

## Propuesta de establecimiento permanente

- Dos bloques: **I. Implantación** (honorarios cerrados por concepto, en una tabla) y **II. Servicios recurrentes** (cuotas mensuales, en otra tabla).
- Las nóminas y la implantación laboral solo se incluyen si va a tener trabajadores. Las nóminas se cotizan por el primer trabajador más un importe por cada nómina adicional.
- Los NIE de los administradores se cotizan por unidad, solo si hacen falta.
- El texto escribe los importes del bloque I y de la nómina adicional **en letra y en número**: «mil cuatrocientos (1.400) euros».
- Quedan fuera, con propuesta aparte: inspecciones, operaciones concretas, precios de transferencia, estados consolidados, el régimen de impatriados («Ley Beckham») y el análisis de la estructura de implantación.

## Qué decide una persona, y no el agente

- Qué hacer cuando la petición no encaja en ninguno de los tres tipos.
- Los honorarios que no están en la orientación.
- Cualquier descuento o cortesía que no sea la prevista en el modelo.
- Cualquier cambio en las cláusulas del anexo.
- Los servicios que van en **propuesta aparte**: el agente los nombra como excluidos, no los presupuesta.
- Enviar la propuesta. El agente nunca envía nada.

## Lo que sabemos y lo que hemos supuesto

| Punto | Qué tomamos | De dónde sale |
|---|---|---|
| Las peticiones llegan por correo, con los servicios que piden | Sabido | Correo del despacho, 27/11/2026 |
| No hay plantilla: se reutiliza la última propuesta enviada | Sabido | Correo del despacho, 27/11/2026 |
| No hay hoja de encargo: un solo documento | Sabido | Correo del despacho, 27/11/2026 |
| No hay tabla de tarifas | Sabido | Correo del despacho, 27/11/2026 |
| Hay propuestas en inglés y en castellano, de tres tipos | Sabido | Las tres propuestas enviadas por el despacho |
| Estructura, textos, extras, IVA, IPC, revisión, anexos | Sabido | Las tres propuestas enviadas por el despacho |
| Clientela: no residentes, sociedades e inversión extranjera | Sabido | Web del despacho |
| Departamento de no residentes en inglés y alemán; web en cuatro idiomas | Sabido | Web del despacho |
| *Legal partners* para lo mercantil, civil e inmobiliario | Sabido | Propuesta de sociedad y web del despacho |
| Los importes de la orientación de honorarios | **Supuesto (ficticios)** | Para la formación |
| El idioma de cada tipo es el de su modelo | **Supuesto** | Solo tenemos un modelo de cada tipo |
| Sociedad en funcionamiento: los importes los fija un socio | **Supuesto** | Solo tenemos el modelo de *start-up* |
| La propuesta se envía por correo, con un correo breve | **Supuesto** | Lo habitual; no tenemos ejemplos |
| Lugar y fecha arriba a la derecha («Palma, …») | **Supuesto** | En las propuestas anonimizadas aparece `**` |
| Los descuentos los aprueba un socio por escrito | **Supuesto** | Regla prudente para el agente |
| Cómo se redacta la cuota global si no se contratan todos los bloques | **Supuesto** | La propuesta solo trae el caso de todos los bloques |
