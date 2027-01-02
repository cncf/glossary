---
title: Operador de Kubernetes
status: Completed
category: Concepto
tags: ["infraestructura", "", ""]
---

Un operador de Kubernetes es un programa auxiliar que se ejecuta dentro de un clúster de Kubernetes
y amplía sus capacidades sin modificar el código central,
lo que permite instalar y gestionar de forma automatizada aplicaciones y recursos complejos.

## Problema que aborda

Cuando queremos ejecutar una aplicación [con estado](/es/stateful-apps/) compleja, como un clúster de base de datos,
tenemos que ocuparnos de muchas tareas operativas para mantenerla en funcionamiento.
Esto es especialmente cierto para propiedades como la alta disponibilidad y la operación sin tiempo de interrupción (zero downtime).
¿Cómo se comporta el clúster ante una actualización o un fallo?
¿Cómo podemos escalarlo hacia arriba o hacia abajo de forma segura?
Estas cuestiones dependen mucho del tipo de tecnología,
porque no todos los clústeres de base de datos se comportan igual al escalar o al fallar.
Por eso Kubernetes no puede ofrecer una forma general de manejar estos escenarios.
Además, este conocimiento suele tenerlo y aplicarlo una persona que lo administra, también llamada operador.
Pero en el mundo nativo de la nube, altamente automatizado, no siempre podemos depender de la intervención manual de una persona para realizar estas operaciones críticas.

## ¿Cómo ayuda?

El operador de Kubernetes es básicamente una abstracción, un modelo,
que permite construir recursos que nos ayudan con los problemas mencionados.
Normalmente, los operadores existentes ofrecen un conjunto de recursos nuevos, conocidos como definiciones de recursos personalizados (CRD, por sus siglas en inglés),
y componentes que se encargan de mantener el estado real del clúster sincronizado con el estado deseado.
Por ejemplo, en un operador para un clúster de base de datos,
estos componentes saben exactamente cómo escalar el clúster hacia arriba o hacia abajo
y qué hacer si falla.
De este modo, no necesitamos ser expertos en esa tecnología para usarla en nuestro clúster de Kubernetes y aprovechar el escalado u otras funciones específicas.

## Términos relacionados

* [Aplicaciones sin estado](/es/stateless-apps/)
* [Aplicaciones con estado](/es/stateful-apps/)
* [Clústeres](/es/cluster/)
