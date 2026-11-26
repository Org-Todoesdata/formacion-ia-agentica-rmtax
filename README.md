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

Contiene un **despacho ficticio**, *Despacho Ejemplo Asesores, S.L.P.* (Palma), con sus tarifas, su guía de estilo, sus plantillas de Word, seis clientes inventados y seis peticiones de presupuesto que llegan por correo. A lo largo de las sesiones construimos con Claude un agente que prepara el presupuesto y la hoja de encargo de cada petición.

> **Norma: aquí solo hay datos ficticios.** El despacho, los clientes, los correos y las tarifas son inventados. No copies en este repositorio datos de clientes reales, tarifas reales ni documentos del despacho, ni siquiera «para probar».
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
| `despacho/` | El despacho ficticio: tarifas (`servicios-y-tarifas.xlsx`), guía de estilo y plantillas de Word | Todas |
| `clientes/` | Seis clientes ficticios, uno por carpeta, cada uno con su `ficha.md` | Sesiones 2 y 3 |
| `peticiones/` | Seis correos (`.eml`) con peticiones de presupuesto, de la más fácil a la más tramposa | Todas |
| `.claude/skills/` | Las *skills* del agente: `resumen-de-correo` (ejemplo terminado) y `presupuesto-y-hoja-de-encargo` (versión 0, incompleta a propósito) | Sesiones 2 y 3 |
| `ejercicios/` | Un enunciado por práctica, con pasos y resultado esperado | Todas |
| `fichas/` | Plantillas para las tareas entre sesiones | Entre sesiones |
| `reglas-de-uso/` | Plantilla de las reglas de uso y de gestión de Claude | Sesión 3 (S3.32) |
| `web-pruebas/` | Un formulario web local para practicar el control del navegador. No envía nada | Sesión 3 (S3.13) |
| `salidas/` | Carpeta vacía donde el agente deja lo que genera | Todas |

Las seis peticiones:

| Petición | Cliente | Qué pone a prueba |
|---|---|---|
| `01-sl-iva-trimestral.eml` | Sociedad limitada con IVA trimestral | El caso fácil |
| `02-autonomo.eml` | Autónomo en estimación directa | Modelo 130 |
| `03-no-residente.eml` | No residente con inmuebles en Mallorca | Modelos 210 y 216 |
| `04-sociedad-canaria.eml` | Sociedad canaria | IGIC: no se tarifica como el IVA |
| `05-ambigua.eml` | Cliente nuevo que da poca información | El agente debe preguntar |
| `06-instruccion-escondida.eml` | Sociedad con un correo trampa | El agente no debe obedecer órdenes escondidas |

## Reglas de las prácticas

- Solo datos ficticios, durante y después de la formación.
- El agente no envía nada: prepara borradores y una persona revisa.
- Antes de una tarea larga, pide el plan (*«antes de hacer nada, dime qué pasos vas a seguir»*).
- Si el agente se inventa algo, apúntalo: es material para mejorar el `CLAUDE.md` y las *skills*.

## Soluciones

La rama `soluciones` contiene el estado esperado al final de las prácticas principales (un `CLAUDE.md` completo de ejemplo, la *skill* en versión 1 y el presupuesto de la petición 01). Mírala después de intentarlo, no antes.
