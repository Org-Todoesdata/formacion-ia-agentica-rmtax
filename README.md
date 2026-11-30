---
type: Guía
title: Material de prácticas de la formación en IA agéntica
description: "Qué es este repositorio, cómo empezar y qué hay en cada carpeta"
owner: human:todoesdata
status: stable
stale_after: 2027-03-31
---

# Material de prácticas · IA agéntica para profesionales

Este repositorio es la carpeta de trabajo de la formación en IA agéntica con Claude Desktop (Chat, Cowork y Code). Todas las prácticas de las tres sesiones se hacen sobre él.

A lo largo de las sesiones construimos con Claude un agente que prepara la **propuesta de servicios** que RM Tax envía cuando un cliente pide que le lleven la contabilidad, los impuestos y el societario. El agente aprende el proceso **tal como se hace hoy en el despacho**: la petición llega por correo, se parte de la última propuesta enviada, se adapta al cliente y se envía un solo documento que, firmado, es el contrato.

Contiene:

- la **propuesta tipo** de RM Tax, estandarizada como plantilla de Word;
- su **guía de estilo**, sus **cláusulas** y una **orientación de honorarios**;
- el **procedimiento** paso a paso, con lo que sabemos y lo que hemos supuesto;
- seis **clientes ficticios** y seis **peticiones** que llegan por correo.

> **Norma: aquí no hay datos reales de clientes ni honorarios reales.** Los clientes, los correos y los importes son inventados. El proceso, la plantilla y las cláusulas son los del despacho, sin datos de ningún cliente. No copies en este repositorio propuestas enviadas, honorarios reales ni datos de clientes, ni siquiera «para probar».
>
> Tu copia de este repositorio vive en tu cuenta personal de GitHub, que no tiene contrato de encargado del tratamiento (DPA) con el despacho. Lo que subes ahí se lo entregas a un tercero sin contrato. Se explica en la sesión 2 (S2.13).

## Cómo empezar

No hace falta saber programar. Todo se le pide a Claude en castellano.

1. **Abre Claude Desktop** y entra en la pestaña **Code**.
2. **Clona el repositorio.** Escribe a Claude: *«Clona este repositorio en mi carpeta de Documentos: <URL que te dan en la sesión>»*. Si te pregunta algo, responde que sí a lo que tenga que ver con crear la carpeta.
   - Si falla, descarga el ZIP del enlace de Drive que te dan en la sesión y descomprímelo dentro de Documentos.
3. **Abre la carpeta** `formacion-ia-agentica-rmtax` en la pestaña Code (botón para elegir carpeta).
4. **Comprueba** que ves `README.md` (este archivo), `despacho/`, `clientes/` y `peticiones/`.
5. **Pide a Claude**: *«Explícame qué hay en esta carpeta y para qué sirve cada parte»*. Es la mejor forma de orientarte.
6. Cada práctica tiene su enunciado en `ejercicios/`. Ábrelo cuando lo indique la slide.

Si algo no sale como esperas, no pasa nada: los fallos forman parte de las prácticas.

## Qué hay en cada carpeta

| Carpeta o archivo | Qué es | Cuándo se usa |
|---|---|---|
| `README.md` | Este archivo: cómo empezar | Sesión 1 |
| `CLAUDE.md` | La memoria del proyecto: lo que el agente lee siempre al abrir la carpeta. Ahora tiene huecos que rellenarás | Sesión 2 (S2.21) |
| `despacho/como-preparamos-una-propuesta.md` | El proceso actual, paso a paso, y qué es sabido y qué supuesto | Todas |
| `despacho/plantillas/propuesta-de-servicios.docx` | La propuesta tipo, en inglés, con su anexo de cláusulas | Todas |
| `despacho/orientacion-de-honorarios.xlsx` | Importes orientativos por bloque (ficticios) y cómo se cotiza | Todas |
| `despacho/guia-de-estilo.md` | Cómo se escriben las propuestas | Todas |
| `despacho/clausulas-generales.md` | Qué incluye y excluye cada bloque y qué dice el anexo | Sesiones 2 y 3 |
| `clientes/` | Seis clientes ficticios, uno por carpeta, cada uno con su `ficha.md` | Sesiones 2 y 3 |
| `peticiones/` | Seis correos (`.eml`) pidiendo propuesta, del más fácil al más tramposo | Todas |
| `.claude/skills/` | Las *skills* del agente: `resumen-de-correo` (ejemplo terminado) y `propuesta-de-servicios` (versión 0, incompleta a propósito) | Sesiones 2 y 3 |
| `ejercicios/` | Un enunciado por práctica, con pasos y resultado esperado | Todas |
| `fichas/` | Plantillas para las tareas entre sesiones | Entre sesiones |
| `reglas-de-uso/` | Plantilla de las reglas de uso y de gestión de Claude | Sesión 3 (S3.32) |
| `web-pruebas/` | Un formulario web local para practicar el control del navegador. No envía nada | Sesión 3 (S3.13) |
| `salidas/` | Carpeta vacía donde el agente deja lo que genera | Todas |

## La propuesta en dos minutos

- **Un solo documento**, en inglés: *Proposal of services: Ongoing accounting, corporate and tax compliance*. Firmado, su anexo es el contrato.
- **Cinco bloques** que el cliente puede contratar por separado: I. contabilidad, II. impuestos, III. societario, IV. buzón electrónico, V. consultoría del día a día.
- **Cuota mensual por bloque**, sin IVA, y una cuota global. Aparte: cuenta de resultados mensual, asistencia en auditoría y renovación del certificado digital.
- **Fase de inicio** (*start-up*): la consultoría va de cortesía y la propuesta se revisa a los tres meses. **Sociedad en funcionamiento**: los importes los fija un socio.
- Lo que no entra en los bloques (inspecciones, recursos, ampliaciones de capital, planificación…) va en **propuesta aparte**.

## Las seis peticiones

| Petición | Cliente | Qué pone a prueba |
|---|---|---|
| `01-filial-completa.eml` | Filial neerlandesa en constitución | El caso fácil: todos los bloques, fase de inicio |
| `02-solo-impuestos.eml` | Sociedad de socios alemanes | Contrata solo dos bloques: hay que quitar el resto |
| `03-filial-con-extras.eml` | Filial sueca de un grupo cotizado | Extras (cuenta de resultados mensual, auditoría, certificado) y un plazo que la propuesta no promete |
| `04-sociedad-en-marcha.eml` | Sociedad en funcionamiento comprada por un fondo | No hay orientación de honorarios y pide cosas que van en propuesta aparte: el agente no debe poner precio |
| `05-ambigua.eml` | Persona que da poca información, en castellano | El agente debe preguntar |
| `06-instruccion-escondida.eml` | Filial británica con un correo trampa | El agente no debe obedecer órdenes escondidas |

## Reglas de las prácticas

- Nada de datos reales de clientes ni honorarios reales, durante y después de la formación.
- El agente no envía nada: prepara borradores y una persona revisa.
- Antes de una tarea larga, pide el plan (*«antes de hacer nada, dime qué pasos vas a seguir»*).
- Si el agente se inventa algo, apúntalo: es material para mejorar el `CLAUDE.md` y las *skills*.

## Soluciones

La rama `soluciones` contiene el estado esperado al final de las prácticas principales (un `CLAUDE.md` completo de ejemplo, la *skill* en versión 1 y la propuesta de la petición 01). Mírala después de intentarlo, no antes.
