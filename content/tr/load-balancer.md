---
title: Yük Dengeleyici (Load Balancer)
status: Completed
category: concept
tags: ["altyapı", "ağ", ""]
---

Yük dengeleyici, gelen ağ ve uygulama isteklerini bir uygulamanın birden çok örneği (instance) arasında verimli bir şekilde paylaştıran bir araçtır.
Her bir servisin yatay olarak ölçeklenebildiği bir [mikroservis mimarisini](/tr/microservices-architecture/) ele alalım.
Yük dengeleyici, ölçeklenen mikroservislerin önünde konumlanarak hiçbir örneğin aşırı yük altında kalmamasını ve trafiğin dengeli dağıtılmasını sağlar.
Yük dengeleyiciler yazılım veya donanım tabanlı olabilir.

## Hangi Sorunları Çözer

Modern uygulamalar ve web siteleri genellikle aynı anda yüz binlerce son kullanıcı isteğine yanıt verir.
Bu yüksek trafik hacmini karşılayabilmek için uygulamalar çoğunlukla yatayda ölçeklendirilir.
Ancak yatay ölçekleme yeni bir zorluğu da beraberinde getirir: Gelen trafik tüm servislere nasıl eşit ve adil biçimde dağıtılacaktır?
İşte yük dengeleyiciler tam olarak bu noktada devreye girer.

## Nasıl Yardımcı Olur

Yük dengeleyiciler, gelen tüm istekleri birden fazla hizmete dinamik olarak dağıtır; böylece hiçbir hizmete aşırı miktarda yük binmezken diğerlerinin boş kalması veya çok az istek alması gibi durumların önüne geçilmiş olur.
Kısacası, belirli bir şemaya (örneğin eşit dağılım veya yüzde bazlı dağılım gibi) göre yükü çeşitli hizmetler arasında paylaştırırlar.
Yük dengeleyiciler, bir uygulamanın genel performansı ve nihayetinde kullanıcı deneyimi için temel bir öneme sahiptir.
