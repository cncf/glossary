---
title: Contenedor sidecar
status: Completed
category: Concepto
tags: ["arquitectura", "aplicación", ""]
---

El contenedor sidecar es una implementación del patrón sidecar.
Una aplicación desplegada en un segundo contenedor se ejecuta junto a la aplicación principal,
que corre en el contenedor principal, y comparte su ciclo de vida.

## Problema que aborda

Hay situaciones comunes a distintas plataformas en las que conviene agrupar [contenedores](/es/container/)
y su ciclo de vida para resolver tareas
como el registro de eventos, el monitoreo y el rastreo de solicitudes, pero también la seguridad y las redes.
Antes de este enfoque, el registro de eventos solía implementarse en el código de la aplicación,
dentro del contenedor.
Esto puede dar lugar a distintas formas de implementar la misma lógica,
según el desarrollador o la aplicación,
lo que normalmente produce sistemas más complejos de mantener y gobernar.
Por ejemplo, actualizar la lógica de registro podría afectar a la aplicación mientras se ejecuta
y así aumentar el riesgo operativo.

## ¿Cómo ayuda?

Aplica el principio de separación de responsabilidades
y permite extender la funcionalidad sin cambiar el código de la aplicación principal,
mediante un proceso separado que se ejecuta en un contenedor secundario.

El contenedor sidecar comparte los mismos recursos que el contenedor principal,
incluidos el almacenamiento y la red.
De este modo, el contenedor principal queda libre para enfocarse en sus tareas funcionales
o en exponer las capacidades del negocio.

Por ejemplo, varios microservicios pueden tener contenedores sidecar
que actúan como agentes de registro y leen del mismo directorio
en el que la aplicación principal escribe sus registros.
