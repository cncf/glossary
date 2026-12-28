---
title: Ingress
status: Completed
category: Tecnología
tags: ["redes", "fundamentos", ""]
---

Un Ingress es un conjunto de reglas que ayuda a gestionar el tráfico que llega desde internet hacia un contenedor o un grupo de contenedores que se ejecutan en un [clúster](/es/cluster/).
Está formado por dos elementos: el recurso Ingress y el controlador de Ingress.
El recurso Ingress es un archivo de configuración que se guarda junto a otros archivos de manifiesto y permite a los administradores configurar el enrutamiento del tráfico externo.
El controlador de Ingress es la tecnología de servidor web que realiza el enrutamiento del tráfico según la configuración del recurso Ingress.

## Problema que aborda

Las aplicaciones web nativas de la nube están formadas por varios servicios y, a menudo, esos [servicios](/es/service/) deben ser accesibles desde internet para que los usuarios los visiten con su navegador.
Para que estos servicios sean accesibles cuando la aplicación se ejecuta en [Kubernetes](/es/kubernetes/), hay que exponer cada servicio de la aplicación al exterior.
La forma más directa sería usar un Service de Kubernetes de tipo balanceador de carga.
Pero crear ese servicio añade un nuevo componente a la infraestructura subyacente.
Esto no solo genera nuevos costos y más trabajo de gestión, sino que cada nuevo balanceador de carga tiene su propia dirección IP externa.
El resultado es una mala experiencia de usuario, porque como usuarios no queremos navegar por distintas URL para acceder a una misma aplicación.

## ¿Cómo ayuda?

Un recurso Ingress permite configurar cómo se reparte y se dirige el tráfico hacia los servicios de una aplicación.
El controlador de Ingress expone un único punto de entrada mediante una URL (`www.example-url.com`) y hace el enrutamiento y el balanceo según las distintas rutas de la URL (`www.example-url.com/path`).
Un controlador de Ingress es un componente que se ejecuta dentro del clúster e interpreta las reglas definidas en el recurso Ingress.
Los operadores del clúster donde se ejecuta la aplicación web eligen un controlador de Ingress concreto entre varias tecnologías posibles, como Nginx, Traefik o HAProxy.
Así, si una aplicación está formada por varios servicios, el usuario puede acceder a ella con una sola URL.
Esto evita tener muchos [balanceadores de carga](/es/load-balancer/) separados en la infraestructura y facilita configurar las reglas del cortafuegos y del balanceador de carga para cada servicio.
Al centralizar el enrutamiento del tráfico y su configuración, Ingress facilita la escalabilidad, optimiza el uso de recursos, reduce costos y mejora la gestión de las aplicaciones que se ejecutan en un clúster.
