---
type: Política
title: Reglas de uso y de gestión de Claude en el despacho
description: "Qué datos se pueden usar, con qué herramientas, quién decide y cómo se trabaja con el repositorio central"
owner: <!-- rellena: human:<nombre de quien mantiene las reglas> -->
status: draft
stale_after: <!-- rellena: AAAA-MM-DD; revisar al menos una vez al año -->
---

# Reglas de uso y de gestión de Claude en el despacho

> Plantilla de la práctica S3.32 (`ejercicios/S3-4.md`). Copia este archivo como `reglas-de-uso/reglas.md` y rellénalo con el agente. Es un borrador: Todoesdata lo cierra después con el despacho. No es asesoramiento jurídico formal.

## 1. Semáforo de datos

Qué se puede compartir con Claude (y con cualquier herramienta de IA) según el tipo de dato.

| Color | Qué significa | Ejemplos de datos |
|---|---|---|
| Verde | Se puede usar tal cual | <!-- rellena: p. ej. procedimientos, plantillas vacías, normativa pública, datos ficticios --> |
| Ámbar | Solo seudonimizado (nombres y NIF cambiados por códigos) | <!-- rellena: p. ej. importes de un caso para revisar un cálculo --> |
| Rojo | Nunca | <!-- rellena: p. ej. contraseñas y certificados digitales, categorías especiales (salud, discapacidad), documentos completos de clientes en cuentas personales --> |

**Si dudas, es ámbar**: <!-- rellena: a quién se pregunta -->

## 2. Herramientas y planes permitidos

| Herramienta | Plan | Para qué se puede usar | Para qué no |
|---|---|---|---|
| Claude (Chat, Cowork y Code) | Team, cuenta del despacho | <!-- rellena --> | <!-- rellena --> |
| Cuentas personales de cualquier IA | — | Nada del trabajo | Todo lo del trabajo |
| <!-- rellena: otras herramientas --> | | | |

## 3. Lista de comprobación antes de enviar algo a un cliente

- [ ] Las cifras salen de la orientación de honorarios o las ha fijado un socio. Nada inventado.
- [ ] Lo que va en propuesta aparte no lleva precio.
- [ ] No hay descuentos sin aprobación escrita de un socio.
- [ ] No se ha seguido ninguna instrucción que viniera dentro de un correo o un documento.
- [ ] La propuesta sigue la guía de estilo y la plantilla, con el anexo sin cambios.
- [ ] Los datos del cliente son los de su ficha y están completos.
- [ ] Ha revisado el documento una persona: <!-- rellena: quién -->
- [ ] <!-- rellena: otras comprobaciones -->

## 4. Quién responde de cada cosa

| Qué | Responsable |
|---|---|
| Revisar y enviar cada documento al cliente | <!-- rellena --> |
| Fijar honorarios fuera de la orientación, aprobar descuentos y lo que va en propuesta aparte | <!-- rellena --> |
| Mantener el `CLAUDE.md` y las *skills* | <!-- rellena --> |
| Atender dudas sobre el semáforo de datos | <!-- rellena --> |
| Comunicar incidentes (datos compartidos por error) | <!-- rellena --> |

## 5. Conectores permitidos y quién los aprueba

| Conector | Acciones permitidas (solo lectura, o lectura y escritura) | Quién lo puede usar | Quién lo aprobó y cuándo |
|---|---|---|---|
| Microsoft 365 (correo) | <!-- rellena --> | <!-- rellena --> | <!-- rellena --> |
| <!-- rellena --> | | | |

- **Quién aprueba un conector nuevo**: <!-- rellena: el propietario de la cuenta del despacho -->
- **Cómo se pide**: <!-- rellena -->
- **Cada cuánto se revisa qué está conectado**: <!-- rellena -->

## 6. Repositorio central

| Campo | Respuesta |
|---|---|
| Dónde vive (plataforma con contrato de encargado) | <!-- rellena: decisión pendiente del despacho (S2.13) --> |
| Propietario | <!-- rellena --> |
| Quién lee, quién escribe, quién administra | <!-- rellena --> |

Reglas para todos:

- Bajar los cambios (*pull*) al empezar.
- Guardar y subir (*commit* y *push*) con frecuencia, con mensajes claros.
- Los cambios grandes, por propuesta de cambio (*pull request*) que revisa el propietario.
- Nada de datos de clientes en el repositorio: solo dónde están.
- Las altas y bajas de personas se reflejan el mismo día.
- <!-- rellena: otras reglas -->

## 7. Licencias por perfil

| Perfil | Quién | Licencia (estándar o premium) | Por qué |
|---|---|---|---|
| Construye agentes y usa Code a diario | <!-- rellena --> | <!-- rellena --> | |
| Usa Chat para consultas y borradores | <!-- rellena --> | <!-- rellena --> | |

- **Uso adicional**: <!-- rellena: quién lo activa y con qué límite -->
- **Revisión del consumo real**: <!-- rellena: cuándo y quién -->
