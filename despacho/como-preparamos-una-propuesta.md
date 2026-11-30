---
type: Procedimiento
title: Cómo preparamos una propuesta de servicios
description: "El proceso actual de RM Tax para responder a una petición de servicios recurrentes, de la petición a la firma"
owner: human:todoesdata
status: stable
stale_after: 2027-03-31
---

# Cómo preparamos una propuesta de servicios

Este es el proceso **tal como se hace hoy** en RM Tax. No es el proceso ideal: es el que el agente tiene que aprender a hacer. Mejorarlo es otra conversación.

## El proceso, paso a paso

1. **Llega la petición por correo.** El cliente escribe indicando los servicios que necesita.
2. **Se toma como base la última propuesta enviada.** No hay plantilla ni hoja de encargo aparte: se abre el último Word enviado y se adapta. En este repositorio, esa «última propuesta» está ya limpia y estandarizada: `despacho/plantillas/propuesta-de-servicios.docx`.
3. **Se adapta al cliente:**
   - lugar y fecha, *Client* y *Addressee*;
   - nombre de la sociedad y a qué se va a dedicar;
   - los bloques de servicios que pide (I a V): se quitan los que no contrata, en los servicios y en los honorarios;
   - si es una sociedad en **fase de inicio** o ya **en funcionamiento** (cambian varios párrafos);
   - los honorarios de cada bloque, los extras y la cuota global.
4. **Los honorarios** salen de la orientación de honorarios (`despacho/orientacion-de-honorarios.xlsx`). Si no hay orientación (sociedad en funcionamiento, servicios fuera de los bloques), los pone un socio.
5. **Un solo documento.** La propuesta lleva al final un **anexo** con las cláusulas del contrato (`despacho/clausulas-generales.md`). Si el cliente la firma y la devuelve, el anexo entra en vigor y ya es el contrato.
6. **Se envía al cliente** con un correo breve.
7. **Si la acepta**, se le envían los formularios de protección de datos y de prevención del blanqueo de capitales, se abre la carpeta compartida y se gestiona la autorización del certificado digital y la domiciliación.
8. **Seguimiento:** en fase de inicio, la propuesta se revisa a los tres meses. Cada enero, las cuotas se actualizan con el IPC.

## Las dos situaciones de la plantilla

| | Fase de inicio (*start-up*) | Sociedad en funcionamiento |
|---|---|---|
| Párrafos marcados `[START-UP]` | Se dejan (sin la etiqueta) | Se quitan |
| Párrafo marcado `[ESTABLISHED COMPANY]` | Se quita | Se deja (sin la etiqueta) |
| Bloque V (consultoría) | Cortesía: no se cobra | Cuota fija o por horas |
| Importes | Orientación de honorarios | Los fija un socio |

## Si el cliente no contrata todos los bloques

- Se quitan los bloques que no contrata, en los servicios **y** en los honorarios, y se renumeran los que quedan.
- La consultoría de cortesía (bloque V) solo se incluye si contrata contabilidad, impuestos y societario (I, II y III), que son los que la absorben.
- En *Comprehensive figures*, en lugar de «If all the running services described above are hired (sections I. to V., both inclusive)», se escribe la suma de los bloques contratados: «The total monthly fee for the services described above would amount to EUR …».
- Los extras del bloque I (cuenta de resultados mensual y auditoría) solo aparecen si se contrata el bloque I.

## Qué decide una persona, y no el agente

- Los honorarios que no están en la orientación.
- Cualquier descuento o cortesía que no sea la del bloque V en fase de inicio.
- Cualquier cambio en las cláusulas del anexo.
- Los servicios que van en **propuesta aparte** (inspecciones, recursos, operaciones societarias, planificación…): el agente los nombra como excluidos, no los presupuesta.
- Enviar la propuesta. El agente nunca envía nada.

## Lo que sabemos y lo que hemos supuesto

| Punto | Qué tomamos | De dónde sale |
|---|---|---|
| Las peticiones llegan por correo, con los servicios que piden | Sabido | Correo del despacho, 27/11/2026 |
| No hay plantilla: se reutiliza la última propuesta enviada | Sabido | Correo del despacho, 27/11/2026 |
| No hay hoja de encargo: un solo documento | Sabido | Correo del despacho, 27/11/2026 |
| No hay tabla de tarifas | Sabido | Correo del despacho, 27/11/2026 |
| Estructura, textos, extras, IVA, IPC, revisión a tres meses, anexo | Sabido | Última propuesta enviada |
| Clientela: no residentes, sociedades e inversión extranjera | Sabido | Web del despacho |
| Departamento de no residentes en inglés y alemán; web en cuatro idiomas | Sabido | Web del despacho |
| *Legal partners* para lo mercantil, civil e inmobiliario | Sabido | Propuesta y web del despacho |
| Los importes de la orientación de honorarios | **Supuesto (ficticios)** | Para la formación |
| Las propuestas se hacen siempre en inglés | **Supuesto** | Solo tenemos el modelo en inglés |
| Sociedad en funcionamiento: los importes los fija un socio | **Supuesto** | Solo tenemos el modelo de *start-up* |
| La propuesta se envía por correo, con un correo breve | **Supuesto** | Lo habitual; no tenemos ejemplos |
| Lugar y fecha arriba a la derecha («Palma, …») | **Supuesto** | En la propuesta anonimizada aparecía `***` |
| Los descuentos los aprueba un socio por escrito | **Supuesto** | Regla prudente para el agente |
| Cómo se redacta la cuota global si no se contratan todos los bloques | **Supuesto** | La propuesta solo trae el caso de todos los bloques |
